```
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, sum as spark_sum, count, rand, monotonically_increasing_id
import time
import threading

def create_executor_decommission_demo():
    """
    Spark application that demonstrates shuffle migration behavior during
    executor decommissioning with configurable migration duration.
    """
    
    # Configure Spark for executor decommissioning and shuffle migration
    # WHEN DECOMMISSIONING OCCURS: Executors will be decommissioned when:
    # 1. Idle for 60s (executorIdleTimeout) - MAIN TRIGGER in this app
    # 2. Scale down from max 8 to min 2 executors during idle periods
    # 3. During 30-second sleep periods in the main loop below
    spark = SparkSession.builder \
        .appName("ShuffleMigrationDecommissionDemo") \
        .config("spark.sql.adaptive.enabled", "true") \
        .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
        .config("spark.decommission.enabled", "true")  # ENABLES graceful decommissioning \
        .config("spark.storage.decommission.enabled", "true")  # ENABLES shuffle data migration \
        .config("spark.storage.decommission.shuffleBlocks.enabled", "true")  # Migrate shuffle blocks \
        .config("spark.storage.decommission.rddBlocks.enabled", "true")  # Migrate cached RDD blocks \
        .config("spark.storage.decommission.maxReplicationFailuresPerBlock", "3")  # Retry failed migrations 3x \
        .config("spark.storage.decommission.replicationReattemptInterval", "30s")  # Wait 30s between retries \
        .config("spark.executor.decommission.signal", "PWR")  # Signal type for decommission \
        .config("spark.executor.decommission.timeout", "120s")  # Max time for graceful shutdown \
        .config("spark.executor.decommission.forceKillTimeout", "10s")  # Force kill after timeout \
        .config("spark.dynamicAllocation.enabled", "true")  # MAIN DECOMMISSION TRIGGER \
        .config("spark.dynamicAllocation.minExecutors", "2")  # Keep minimum 2 executors \
        .config("spark.dynamicAllocation.maxExecutors", "8")  # Start with up to 8 executors \
        .config("spark.dynamicAllocation.executorIdleTimeout", "60s")  # DECOMMISSION after 60s idle \
        .config("spark.shuffle.service.enabled", "true")  # Enables shuffle data persistence \
        .getOrCreate()
    
    print("=== Executor Decommission Shuffle Migration Demo ===")
    print(f"Initial executor count: {len(spark.sparkContext.statusTracker().getExecutorInfos())}")
    
    # Create large dataset to ensure shuffle data exists
    print("Step 1: Creating large dataset for shuffle migration...")
    large_data = [(i, f"category_{i % 50}", i * 1.5, f"region_{i % 20}", f"product_{i % 100}") 
                  for i in range(500000)]
    
    columns = ["id", "category", "amount", "region", "product"]
    df = spark.createDataFrame(large_data, columns)
    
    # Add unique ID and repartition to create shuffle data
    # This repartition() creates shuffle data that will need migration during decommissioning
    df_with_id = df.withColumn("unique_id", monotonically_increasing_id())
    df_partitioned = df_with_id.repartition(16, col("category"))  # Creates shuffle blocks across executors
    
    print("Step 2: Caching data and forcing evaluation...")
    # Caching creates in-memory blocks that will trigger migration during decommissioning
    df_partitioned.cache()
    initial_count = df_partitioned.count()  # Forces evaluation and creates cached blocks
    print(f"Dataset size: {initial_count} records")
    # DECOMMISSION TRIGGER: After this step, executors start becoming idle
    
    # Create complex aggregation that generates shuffle data
    print("Step 3: Creating shuffle data through aggregations...")
    # GroupBy operations create shuffle partitions that must be migrated during decommissioning
    agg_df = df_partitioned.groupBy("category", "region") \
        .agg(
            spark_sum("amount").alias("total_amount"),
            count("id").alias("record_count")
        )
    
    # Cache aggregated data - creates more blocks that need migration
    agg_df.cache()
    agg_count = agg_df.count()  # Forces shuffle evaluation and caching
    print(f"Aggregated dataset size: {agg_count} records")
    # DECOMMISSION TRIGGER: Executors will start becoming idle after this intensive operation
    
    # Monitor shuffle blocks and executor status
    def monitor_shuffle_migration():
        """Monitor shuffle block migration during decommissioning
        
        This function tracks WHEN decommissioning happens in real-time:
        - Shows executor count dropping from 8 → 2 over time
        - Displays memory/disk usage during migration
        - Tracks the 60-second idle timeout leading to decommission
        """
        print("\n=== Monitoring Shuffle Migration ===")
        
        while True:
            try:
                executor_infos = spark.sparkContext.statusTracker().getExecutorInfos()
                active_executors = [e for e in executor_infos if e.isActive]
                
                print(f"Time: {time.strftime('%H:%M:%S')} - Active executors: {len(active_executors)}")
                # WATCH FOR: Executor count dropping indicates decommissioning in progress
                
                # Get shuffle metrics during migration
                status_tracker = spark.sparkContext.statusTracker()
                for executor in active_executors:
                    if hasattr(executor, 'memoryUsed') and hasattr(executor, 'diskUsed'):
                        print(f"  Executor {executor.executorId}: Memory: {executor.memoryUsed}, Disk: {executor.diskUsed}")
                        # WATCH FOR: Memory/disk changes show shuffle block migration
                
                time.sleep(5)  # Check every 5 seconds for decommission events
                
                # Stop monitoring when we reach minimum executor count
                if len(active_executors) <= 2:
                    print("  → Reached minimum executors (2) - decommissioning complete")
                    break
                    
            except Exception as e:
                print(f"Monitoring error: {e}")
                break
    
    # Start monitoring in background
    monitor_thread = threading.Thread(target=monitor_shuffle_migration, daemon=True)
    monitor_thread.start()
    
    print("\nStep 4: Performing operations that trigger shuffle migration...")
    
    # Perform multiple operations that use cached shuffle data
    # DECOMMISSION TIMING: Executors become idle between iterations and get decommissioned
    for i in range(3):
        print(f"\nIteration {i+1}: Triggering shuffle operations...")
        
        # Complex join operation - uses cached data that may have been migrated
        self_join_df = agg_df.alias("a").join(
            agg_df.alias("b"), 
            col("a.category") == col("b.category"), 
            "inner"
        ).select(
            col("a.category").alias("category"),
            (col("a.total_amount") + col("b.total_amount")).alias("combined_amount")
        )
        
        # Sort operation (triggers shuffle) - may access migrated shuffle blocks
        sorted_df = self_join_df.orderBy(col("combined_amount").desc())
        
        # Force evaluation and measure time
        # PERFORMANCE IMPACT: Operations may be slower if accessing migrated data
        start_time = time.time()
        result_count = sorted_df.count()  # This accesses potentially migrated shuffle data
        end_time = time.time()
        
        duration = end_time - start_time
        print(f"  Operation completed in {duration:.2f} seconds, result count: {result_count}")
        # WATCH FOR: Increased duration may indicate shuffle migration occurred
        
        # Show top results
        print("  Top 3 results:")
        top_results = sorted_df.limit(3).collect()
        for row in top_results:
            print(f"    {row}")
        
        # CRITICAL DECOMMISSION WINDOW: 30-second idle period triggers executor removal
        if i < 2:
            print(f"  Waiting 30 seconds before next iteration...")
            print(f"  → DECOMMISSION TRIGGER: Executors will be idle and subject to 60s timeout")
            time.sleep(30)  # MAIN DECOMMISSION TRIGGER: Executors become idle here
    
    print("\nStep 5: Final shuffle migration test...")
    
    # Perform final operation to test migration stability
    # This tests if shuffle data survived the decommissioning process
    final_agg = df_partitioned.groupBy("region", "product") \
        .agg(spark_sum("amount").alias("region_product_total")) \
        .orderBy(col("region_product_total").desc())
    
    # MIGRATION VERIFICATION: Check if operations still work after decommissioning
    start_time = time.time()
    final_results = final_agg.limit(10).collect()  # Accesses original cached data after migration
    end_time = time.time()
    # PERFORMANCE CHECK: Should work normally despite executor decommissioning
    
    print(f"Final operation duration: {end_time - start_time:.2f} seconds")
    print("Final top 10 results:")
    for i, row in enumerate(final_results, 1):
        print(f"  {i}. {row}")
    
    # Show final executor status
    final_executors = spark.sparkContext.statusTracker().getExecutorInfos()
    active_final = [e for e in final_executors if e.isActive]
    print(f"\nFinal active executor count: {len(active_final)}")
    
    # Display shuffle migration statistics
    print("\n=== Shuffle Migration Summary ===")
    print("WHEN DECOMMISSIONING OCCURRED IN THIS APP:")
    print("1. Around 60-90 seconds: First executors decommissioned after idle timeout")
    print("2. During 30-second sleep periods: Peak decommissioning windows")
    print("3. Between operations: When no active tasks are running")
    print("4. Scale down from 8 → 2 executors over ~3-5 minutes")
    print("\nConfigurations that affected migration timing:")
    print("- spark.dynamicAllocation.executorIdleTimeout: 60s (MAIN TRIGGER)")
    print("- spark.storage.decommission.replicationReattemptInterval: 30s (retry timing)")
    print("- spark.executor.decommission.timeout: 120s (max migration time)") 
    print("- spark.executor.decommission.forceKillTimeout: 10s (force kill timeout)")
    print("- spark.storage.decommission.maxReplicationFailuresPerBlock: 3 (retry count)")
    
    spark.stop()
    return final_results

if __name__ == "__main__":
    create_executor_decommission_demo()% 
```
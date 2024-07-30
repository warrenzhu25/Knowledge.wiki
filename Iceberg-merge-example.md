```

import org.apache.commons.io.FileUtils
import org.apache.spark.sql.SparkSession
import org.apache.spark.sql.functions._
import org.apache.spark.sql.types.IntegerType

import java.io.File

object IcebergMerge {
  def main(args: Array[String]): Unit = {

    val spark = SparkSession
      .builder()
      .appName("IcebergMerge")
      .master("local[*]")
      .config("spark.sql.extensions", "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions")
      .config("spark.sql.catalog.local", "org.apache.iceberg.spark.SparkCatalog")
      .config("spark.sql.catalog.local.type", "hadoop")
      .config("spark.sql.catalog.local.warehouse", "/Users/warrenzhu/iceberg")
      .config("spark.sql.defaultCatalog", "local")
      .config("spark.sql.sources.v2.bucketing.enabled", "true")
      .config("spark.sql.sources.v2.bucketing.partiallyClusteredDistribution.enabled", "true")
      .config("spark.sql.iceberg.planning.preserve-data-grouping", "true")
      .config("spark.sql.sources.v2.bucketing.pushPartValues.enabled", "true")
      .config("spark.sql.join.preferSortMergeJoin", "false")
      .config("spark.sql.shuffle.partitions", "8")
//      .config("spark.sql.autoBroadcastJoinThreshold", "-1")
      .getOrCreate()

    val file = new File("/Users/warrenzhu/iceberg")
    if (file.exists()) FileUtils.deleteDirectory(file)

    // Create a table
    println("Creating a table")
    spark.sql("CREATE TABLE oldData(id long, value string) USING iceberg PARTITIONED BY (bucket(8, id)) TBLPROPERTIES ('write.spark.fanout.enabled'='true')")

    val data = spark.range(0, 50000000)
      .withColumn("value", lit("old"))
    data.writeTo("oldData").append()

    spark.sql("CREATE TABLE newData(id long, value string) USING iceberg PARTITIONED BY (bucket(8, id))")
    // Upsert (merge) new data

    println("Upsert new data")
    val newData = spark.range(0, 500)
      .withColumn("value", lit("new")).toDF()
      .writeTo("newData").append()

    println("Upsert done")

    spark.sql("MERGE INTO oldData AS a" +
      "      USING `newData` AS b" +
      "      ON a.id = b.id" +
      "      WHEN MATCHED THEN UPDATE SET *" +
      "      WHEN NOT MATCHED THEN INSERT *")

    Thread.sleep(1000000000)
  }
}

```
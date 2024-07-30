```
import org.apache.spark.{SparkConf, SparkContext}
import org.apache.spark.sql.{SparkSession, SQLContext}
import io.delta.tables._
import org.apache.spark.sql.functions._
import org.apache.commons.io.FileUtils
import org.apache.spark.sql.catalyst.dsl.expressions.{DslAttr, StringToAttributeConversionHelper}
import org.apache.spark.sql.delta.sources.DeltaSQLConf
import org.apache.spark.sql.types.IntegerType

import java.io.File

object Quickstart {
  def main(args: Array[String]): Unit = {

    val spark = SparkSession
      .builder()
      .appName("Quickstart")
      .master("local[*]")
      .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
      .config(
        "spark.sql.catalog.spark_catalog",
        "org.apache.spark.sql.delta.catalog.DeltaCatalog"
      )
//      .config(DeltaSQLConf.MERGE_USE_PERSISTENT_DELETION_VECTORS.key, "true")
      .config("spark.sql.sources.v2.bucketing.enabled", "true")
      .config("spark.sql.sources.v2.bucketing.partiallyClusteredDistribution.enabled", "true")
      .config("spark.sql.sources.v2.bucketing.pushPartValues.enabled", "true")
      .config("spark.sql.join.preferSortMergeJoin", "false")
      .config("spark.sql.shuffle.partitions", "4")
//      .config("spark.sql.autoBroadcastJoinThreshold", "-1")
      .getOrCreate()

    val file = new File("/tmp/delta-table")
    if (file.exists()) FileUtils.deleteDirectory(file)

    // Create a table
    println("Creating a table")
    val path = file.getCanonicalPath

    spark.sql("CREATE TABLE delta.`/tmp/delta-table` (id long, par int, value string) USING DELTA PARTITIONED BY (par) TBLPROPERTIES ('delta.enableDeletionVectors' = 'true')")

    var data = spark.range(0, 50000000)
      .withColumn("par", expr("id % 4").cast(IntegerType))
      .withColumn("value", lit("old"))
    data.write.format("delta").mode("overwrite")
      .partitionBy("par")
      .save(path)

    spark.sql("DESC DETAIL delta.`/tmp/delta-table`")
      .show(truncate = false)

    // Upsert (merge) new data

    println("Upsert new data")
    val newData = spark.range(0, 500)
      .withColumn("par", expr("id % 4").cast(IntegerType))
      .withColumn("value", lit("new")).toDF()
    val deltaTable = DeltaTable.forPath(path)

    deltaTable
      .as("oldData")
      .merge(newData.as("newData"), "oldData.par = newData.par and oldData.id = newData.id")
      .whenMatched()
      .updateAll()
      .whenNotMatched()
      .insertAll()
      .execute()

    println("Upsert done")
    Thread.sleep(1000000000)
  }
}

```
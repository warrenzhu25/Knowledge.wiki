
# Spark 3 only support

## Java or Scala

Customers might need to rebuild project as Spark 3 used Scala 2.12 while Spark 2.4 used Scala 2.11. Scala 2.11 and 2.12 are mostly source compatible, but not binary compatible. For breaking changes, please refer https://www.scala-lang.org/news/2.12.0/.
Below changes are needed:
> 1. Change Scala version for all Scala dependencies
> 2. Change Spark version for all spark dependencies
> 3. Change all spark dependencies have `provided` scope except external dependencies such as `spark-sql-kafka-0-10`

Sample pom.xml as below:

```
  <properties>
    <spark.version>3.0.1</spark.version>
    <scala.version.major>2.12</scala.version.major>
    <scala.version.minor>10</scala.version.minor>
    <scala.version>${scala.version.major}.${scala.version.minor}</scala.version>
  </properties>

  <dependencies>

    <dependency>
      <groupId>org.scala-lang</groupId>
      <artifactId>scala-library</artifactId>
      <version>${scala.version}</version>
      <scope>provided</scope>
    </dependency>

    <dependency>
      <groupId>org.apache.spark</groupId>
      <artifactId>spark-core_${scala.version.major}</artifactId>
      <version>${spark.version}</version>
      <scope>provided</scope>
    </dependency>
    <dependency>
      <groupId>org.apache.spark</groupId>
      <artifactId>spark-sql_${scala.version.major}</artifactId>
      <version>${spark.version}</version>
      <scope>provided</scope>
    </dependency>

    <dependency>
      <groupId>org.apache.spark</groupId>
      <artifactId>spark-sql-kafka-0-10_${scala.version.major}</artifactId>
      <version>${spark.version}</version>
    </dependency>
    
  </dependencies>

```

## PySpark 

No change needed if customers didn't use external Scala libraries.

# Use Spark 3 as default but also support Spark 2.4

Use config `spark.yarn.archive=spark-2.4.zip`.

## Spark-submit

Spark-submit 3 is not backward compatible due to some configs are moved from `__spark_conf__.properties` to `__spark_dist_cache__.properties`. Details please refer https://github.com/apache/spark/pull/23338

## PySpark

Spark-submit has no way to provide a remote pyspark archive. So if we pass spark.yarn.achive with 2.4, pyspark should also be matched. Please refer https://github.com/apache/spark/pull/30282

```
  private def findPySparkArchives(): Seq[String] = {
    sys.env.get("PYSPARK_ARCHIVES_PATH")
      .map(_.split(",").toSeq)
      .getOrElse {
        val pyLibPath = Seq(sys.env("SPARK_HOME"), "python", "lib").mkString(File.separator)
        val pyArchivesFile = new File(pyLibPath, "pyspark.zip")
        require(pyArchivesFile.exists(),
          s"$pyArchivesFile not found; cannot run pyspark application in YARN mode.")
        val py4jFile = new File(pyLibPath, PythonUtils.PY4J_ZIP_NAME)
        require(py4jFile.exists(),
          s"$py4jFile not found; cannot run pyspark application in YARN mode.")
        Seq(pyArchivesFile.getAbsolutePath(), py4jFile.getAbsolutePath())
      }
  }
```

## Jupyter Notebook
We can assume most code inside Jupyter only relies on Spark public API. Spark 3 won't break them.

## Livy
1. Batch session can support both.
2. Interactive session only support Spark 3. As this is mainly used by Jupyter Notebook, it's not an issue.

## External shuffle service
Add `spark.shuffle.useOldFetchProtocol=true` if your spark app used external shuffle service

## Effort estimation

| Task | Time Estimation (Days) |
|---|---|
| Support 2.4 spark.yarn.archive in Spark-submit 3 | 2 |
| Support pass pyspark archive in Spark-submit 3 | 3 |
| Add tests for both spark 3 and 2.4 | 10 |

## FAQ

* How to verify Spark 3.0.1 is used
  You can confirm version from the top left corner of Spark UI or history server.

* How `spark.yarn.archive` works internally
  The archive should contain jar files in its root directory. When this is set, spark will use provided archive to start driver and executors without affecting current cluster deployment.

* How to solve strange `java.lang.NoSuchMethodError` or `java.lang.ClassNotFoundException`
  This is most likely caused by spark or scala version conflict. Please double check below things and rebuild your project.

1. Make sure all scala version are updated
2. Make sure all spark dependencies are updated with correct scala version and spark version.
3. Make sure all spark dependencies have `provided` scope except `spark-sql-kafka-0-10`
***

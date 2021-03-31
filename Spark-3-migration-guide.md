# How to test workload before deployment

As old proxy portal will be deprecated soon, Spark 3 only support Livy submission.

## Java or Scala

1. You might need to rebuild project based on below example pom as below. 
   The reason is Spark 3 used Scala 2.12, Scala 2.11 and 2.12 are mostly source compatible, but not binary compatible. For breaking changes, please refer https://www.scala-lang.org/news/2.12.0/. Sample pom.xml as below:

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

2. Add `spark.yarn.archive=hdfs://<subcluster>/projects/Spark/Runtime/spark-3.0-jars-1210.zip`. 

Sample command as below
```
spark-submit.cmd 
--master yarn 
--deploy-mode cluster 
--class org.apache.spark.examples.SparkPi 
--conf "spark.yarn.archive=hdfs://MTPrime-CO4-0/projects/Spark/Runtime/spark-3.0-jars-1210.zip" hdfs://MTPrime-CO4-0/<HOMEDIR>/spark-examples_2.11-2.4.4.jar
```

Livy reqeust body as below
```
{
    "conf": {
        "spark.yarn.archive": "hdfs://MTPrime-CO4-0/projects/Spark/Runtime/spark-3.0-jars-1210.zip"
        },
    "file": "hdfs://MTPrime-CO4-0/<HOMEDIR>/spark-examples_2.11-2.4.4.jar",
    "className": "org.apache.spark.examples.SparkPi",
    "proxyUser": "your alias"
}
```

## PySpark

1. Add `spark.yarn.archive=hdfs://<subcluster>/projects/Spark/Runtime/spark-3.0-jars-1210.zip`.
2. Add `spark.yarn.pyspark.archives=hdfs://<subcluster>/projects/Spark/Runtime/pyspark-3.zip,hdfs://<subcluster>/projects/Spark/Runtime/py4j-0.10.9-src.zip`.

Sample command as below
```
spark-submit.cmd 
--master yarn 
--deploy-mode cluster 
--conf "spark.yarn.archive=hdfs://MTPrime-CO4-0/projects/Spark/Runtime/spark-3.0-jars-1210.zip"
--conf "spark.yarn.pyspark.archives=hdfs://MTPrime-CO4-0/projects/Spark/Runtime/pyspark-3.zip,hdfs://MTPrime-CO4-0/projects/Spark/Runtime/py4j-0.10.9-src.zip"
hdfs://MTPrime-CO4-0/<HOMEDIR>/pi.py
```

## DotNet for spark

1. Add `spark.yarn.archive=hdfs://<subcluster>/projects/Spark/Runtime/spark-3.0-jars-1210.zip`. 
2. Use `microsoft-spark-3.0.x-0.6.0.jar`

Sample command as below
```
spark-submit 
--master yarn
--deploy-mode cluster
--files hdfs://MTPrime-CO4-0/<HOMEDIR>/Microsoft.Spark.Worker.exe,hdfs://MTPrime-CO4-0/<HOMEDIR>/Microsoft.Spark.CSharp.Examples.exe
--class org.apache.spark.deploy.DotnetRunner  
--conf "spark.yarn.archive=hdfs://MTPrime-CO4-0/projects/Spark/Runtime/spark-3.0-jars-1210.zip" 
hdfs://MTPrime-CO4-0/projects/Spark/Runtime/microsoft-spark-3.0.x-0.6.0.jar Microsoft.Spark.CSharp.Examples.exe Sql.Batch.Basic hdfs://MTPrime-CO4-0/<HOMEDIR>/people.json
```

Livy request body as below:

```
{
  "args" : [ "Microsoft.Spark.CSharp.Examples.exe", "Sql.Batch.Basic", "hdfs://MTPrime-CO4-0/<HOMEDIR>/people.json" ],
  "files" : ["hdfs://MTPrime-CO4-0/<HOMEDIR>/Microsoft.Spark.Worker.exe" ,"hdfs://MTPrime-CO4-0/<HOMEDIR>/Microsoft.Spark.CSharp.Examples.exe"],
  "className" : "org.apache.spark.deploy.dotnet.DotnetRunner",
  "proxyUser" : "your alias",
  "file" : "hdfs://MTPrime-CO4-0/projects/Spark/Runtime/microsoft-spark-3-0_2.12-1.0.0.jar",
  "conf" : {
    "spark.yarn.archive" : "hdfs://MTPrime-CO4-0/projects/Spark/Runtime/spark-3.0-jars-1210.zip"
  }
}
```

## External shuffle service
Add `spark.shuffle.useOldFetchProtocol=true` if your spark app used external shuffle service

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
 
* Can I still use old version spark after release
You can still use 2.4 by using `spark.yarn.archive=hdfs://<subcluster>/projects/Spark/Runtime/spark-2.4-jars-1210.zip`. But MT don't provide SLA guarantee for 2.4. Spark 2.3 is unsupported after release.
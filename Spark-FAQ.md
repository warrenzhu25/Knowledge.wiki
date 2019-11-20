## How to enable debug level log in Yarn cluster

1. Update `log4j.properties`. Change `log4j.rootCategory=DEBUG`
2. Upload `log4j.properties` into hdfs
2. Use following command to submit 
```
spark-submit
--master yarn
--deploy-mode cluster
--class org.apache.spark.examples.SparkPi
--files "hdfs://log4j.properties" 
--conf "spark.driver.extraJavaOptions=-Dlog4j.configuration=log4j.properties" 
--conf "spark.executor.extraJavaOptions=-Dlog4j.configuration=log4j.properties" 
spark-examples_2.11-2.4.4.jar
```
## How to use spark.yarn.archive

```
spark-submit
--conf "spark.yarn.archive=hdfs://jars.zip"
```

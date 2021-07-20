# Requirements
1. Customer can access driver/executor logs when spark app is running
2. Customer can access driver/executor logs after spark app finished
3. Spark UI could reuse customer's existed k8s logging solution without duplicating logging solution and storage.

# Overview
1. Log collect
2. Log storage
3. Log access and display

## Log collect
* Use a node-level logging agent that runs on every node as DeamonSet.
  Generic way could collect all container logs.
  - ![](https://d33wubrfki0l68.cloudfront.net/2585cf9757d316b9030cf36d6a4e6b8ea7eedf5a/1509f/images/docs/user-guide/logging/logging-with-node-agent.png)
* Include a dedicated sidecar container for logging in an application pod.
  Current way of BDC to collect logs.
  - ![](https://d33wubrfki0l68.cloudfront.net/d55c404912a21223392e7d1a5a1741bda283f3df/c0397/images/docs/user-guide/logging/logging-with-sidecar-agent.png)
* Push logs directly to a backend from within an application.
  Might require code change in spark side
  - ![](https://d33wubrfki0l68.cloudfront.net/0b4444914e56a3049a54c16b44f1a6619c0b198e/260e4/images/docs/user-guide/logging/logging-from-application.png)

## Log Storage
* s3
  - Only api access provided, need to add Spark UI to parse and display logs
* Loki
  - like Prometheus, but for logs.
  - Work with Grafana smoothly, Spark UI cand link directly to Grafana UI
  - Fit in Prometheus system, but DBC used InfluxDB. Should we change into Prometheus
* Any storage customer already used
  - Theoretically, we can support any log storage. For log solutions has UI such ELK, it's just a link from Spark UI.

## Log access and display
  - Add `spark.k8s.logStorageType=(s3, loki, elk)` and `spark.k8s.logUrlPattern=()`
  - Container logs in located at `/var/log/containers/<pod_name>_<namespace>_<container_name>-<container_id>.log`
```
ls /var/log/containers/ | grep spark
sparkhead-0_test_fluentbit-dba88baae5c094c892b841cbbadd8fa096ad0107130ba1421e732d41fb276466.log
sparkhead-0_test_hadoop-hivemetastore-8800fa05fdd65756548d4cd49b5921ab47483f97a8997768f9caf1fe83bd0d89.log
sparkhead-0_test_hadoop-livy-sparkhistory-9dc32ec2d61e450294e2420b820355373d81ccace57e356b5a023e5f55263a45.log
sparkhead-0_test_hadoop-yarn-jobhistory-aad839930c9d3fd8747265c13a84f65b5b36ee6ba42f8fc128e1728388828daf.log
spark-pi-41a5857aace59e38-exec-2_test_spark-kubernetes-executor-e685d28d270688b639194e485814cf27864f0fdd2fb7c396aece51e9f0c6d96a.log
```
  - Pod logs is located at `/var/log/pods/<namespace>_<pod_name>_<pod_id>/<container_name>/`

```

gcloud container clusters create warren-gke --project dataproc-autoscaling \
    --num-nodes=1 \
    --region=us-central1 \
    --enable-autoscaling --min-nodes=0 --max-nodes=100 \
    --machine-type=n2-standard-4 \
    --local-ssd-count=1 \
    --workload-pool=dataproc-autoscaling.svc.id.goog \
    --autoscaling-profile optimize-utilization

gcloud dataproc clusters gke create warren-dpgke3 \
    --project=dataproc-autoscaling \
    --region=us-central1 \
    --gke-cluster=warren-gke3 \
    --spark-engine-version=latest \
    --staging-bucket=warrenzhu \
    --history-server-cluster=warrenzhu-phs \
    --pools="name=dp,roles=default,machineType=e2-standard-4,min=0,max=300" \
    --setup-workload-identity



gcloud dataproc jobs submit spark --class=com.microsoft.TpchBenchmark \
  --project=dataproc-autoscaling \
  --cluster=warren-dpgke \
  --labels warren-$name=$counter \
  --properties ^@^spark.kubernetes.driver.request.cores=3000@spark.driver.memory=8000m@spark.kubernetes.container.image.pullPolicy=Always@spark.kubernetes.executor.limit.cores=3000m@spark.kubernetes.container.image=gcr.io/google.com/hadoop-cloud-dev/warrenzhu-me:dpgke-rss@spark.kubernetes.executor.request.cores=3000m@spark.executor.memoryOverhead=3000m@spark.executor.memory=9000m@spark.executor.instances=100@spark.executor.cores=4@spark.sql.shuffle.partitions=600@spark.stage.maxConsecutiveAttempts=10@spark.app.name=$name-$counter \
  --jars=gs://warrenzhu/jars/tpc-benchmark.jar \
  --region=us-central1 \
  -- \
  -d gs://dataproc-performance/datasets/tpch/sf3000_parquet \
  -r gs://warrenzhu/tpcds/$today &> $name-$counter.log &

```
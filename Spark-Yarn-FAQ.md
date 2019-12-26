
1. Do we have MT specific feature list? Are there some important ones we should be aware from spark side?
2. How Yarn detects CPU usage and enforce CPU limits? If real CPU usage is higher than allocated, will the spark executor process be throttled or killed? Does Yarn support cpuset which binds process to some specific CPU cores?
3. How Yarn detects physical and virtual memory usage and enforce limits? I suppose container got killed if exceeding memory limits.
4. As I know, MT Yarn will use the local version of spark library on node. What's the motivation for this change? One related issue is.
5. Sometimes we see container killed by terminated due to some unknown reasons. Any places or logs we can check the cause?
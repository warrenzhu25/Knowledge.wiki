## The mystery of Lettuce Azure redis cluster recovery time

### Background

Recently I'm testing the recovery time of popular Redis client library such as StackExchagne.Redis, Jedis and Lettuce when experiencing Azure redis cluster master node rebooting. Lettuce gave me a suprising and amazing result to make me think there must be some back magic inside.

I haven't done any special configuration in Lettuce. It's just common cluster client pool with specified seed hostname, password, port and ssl enabled.

```java
    public GenericObjectPool<StatefulRedisClusterConnection<String, String>> createInstance(){
        RedisURI redisUri = RedisURI.Builder.redis("{yourHost.redis.cache.windows.net}").withPassword("yourAccessKey").withSsl(true).withPort(6380).build();
        RedisClusterClient clusterClient = RedisClusterClient.create(redisUri);
        ClusterTopologyRefreshOptions topologyRefreshOptions = ClusterTopologyRefreshOptions.builder()
                .enableAllAdaptiveRefreshTriggers()
                .build();
        clusterClient.setOptions(ClusterClientOptions.builder()
                .topologyRefreshOptions(topologyRefreshOptions)
                .build());
        return ConnectionPoolSupport
                .createGenericObjectPool(() -> clusterClient.connect(), configuration.getPoolConfig());
    }
```

### Azure redis cluster implementation

Based on https://docs.microsoft.com/en-us/azure/redis-cache/cache-how-to-premium-clustering, I did some testing

#### One shard cluster with 2 nodes 

```bash
# Run many times, same result, means that LB always forward reqeust to master
# Is that possible only master send live heartbeat to LB? LB consider slave as dead
redis-cli -h azureRedisClusterName -p 6379 -a accessKey cluster nodes 
b3f85327f9f2e5e204e66ea6a6bb826932b1e59a 52.224.177.83:13000 slave dcfd4b22ee42a3cc89714044e40c184542ebb60a 0 1519439608523 2 connected
dcfd4b22ee42a3cc89714044e40c184542ebb60a 52.224.177.83:13001 myself,master - 0 0 2 connected 0-16383

# Slave node always get MOVED error, means that no port forward to master
redis-cli -h azureRedisClusterName -p 13000 -a accessKey get foo
(error) MOVED 12182 52.224.177.83:13001

# Master worked as expected
redis-cli -h azureRedisClusterName -p 13001 -a accessKey get foo
foo
```

#### 2 shards cluster with 4 nodes

```bash
# LB always sent traffic to master instead of slave
redis-cli -h azureRedisClusterName -p 6379 -a accessKey cluster nodes 
68193fde720fcaa7ab7333e1a6a44ea06c7cf06e 52.170.195.50:13000 master - 0 1519461247434 0 connected 0-8191
4990514daa945b215f4ba8e576c463ef355dfdd9 52.170.195.50:13003 slave 0f471b3cf33c8e2512ff4088c864f92da436df9f 0 1519461248527 2 connected
deaa49e9444e9fedf5813f8d791437ae3c73b36d 52.170.195.50:13001 slave 68193fde720fcaa7ab7333e1a6a44ea06c7cf06e 0 1519461249184 0 connected
0f471b3cf33c8e2512ff4088c864f92da436df9f 52.170.195.50:13002 myself,master - 0 0 2 connected 8192-16383

0f471b3cf33c8e2512ff4088c864f92da436df9f 52.170.195.50:13002 master - 0 1519461771704 2 connected 8192-16383
68193fde720fcaa7ab7333e1a6a44ea06c7cf06e 52.170.195.50:13000 myself,master - 0 0 0 connected 0-8191
deaa49e9444e9fedf5813f8d791437ae3c73b36d 52.170.195.50:13001 slave 68193fde720fcaa7ab7333e1a6a44ea06c7cf06e 0 1519461772799 0 connected
4990514daa945b215f4ba8e576c463ef355dfdd9 52.170.195.50:13003 slave 0f471b3cf33c8e2512ff4088c864f92da436df9f 0 1519461772689 2 connected
```

### Conclusion

Assumption: **LB** for load balancer, Node 0 is **master** and 1 is **slave** initially. 

Azure redis cluster implementation: LB randomly chooses live node to forward request. Slave will forward request to its master. Other features are same as redis cluster. So I suppose no **MOVED** response in Azure's normal case?

1. Lettuce client use LB as seed to do nodes discovery by calling CLUSTER NODES

```
node0 - master,myself
node1 - slave
```

2. We must have one node containing the __myself__ flag, then this node's url will be replaced into LB's url since it contains __myself__. [Lettuce issue](https://github.com/lettuce-io/lettuce-core/issues/451) The nodes become:
```
LB - master,myself
node1 - slave
```
3. Since we discover one more node1 in this phase, discover will happen again using node1 as the seed. Now we have two nodes topology based on two nodes' view
```
LB's view:
    LB - master,myself
    node1 - slave
Node1's view:
    node0 - master
    node1 - slave,myself
```
4. Magic happens in this step. Lettuce select one view based on total live nodes. And before that, it __shuffled__ the views and __sorted__ the view by decreasing live nodes count. Both view has same live nodes count, leading us to 2 senarioes randomly.

5. Senario 1 - seconds recovery
   - LB's view is choosen. 
   - When master start rebooting, LB only forward requests to live slave before old master become alive again.
   - Before live salve been promoted to master, we may get a command timeout since the request were forwarded to old master from live slave. Or MOVED response since forwarding channel is already broken. 
   - After live slave node become master, cluster worked as usual
   - The recover time is less than NODE_TIMEOUT in redis cluster

6. Senario 2 - minutes recovery
   - node1's view is choosen. 
   - Requests always sent to old master(node0) unless slots assignment being refreshed. It's similar case as Jedis.
   - When master start rebooting, we always failed to connect
   - After master is alive, we got MOVED response since slots are assigned to old slave. Then slot topology refreshment will be triggered if option is enabled in our code.
   - The recover time is at least master reboot time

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

### Conclusion

Assumption: **LB** for load balancer, Node 0 is **master** and 1 is **slave** initially. 

Azure redis cluster implementation: LB randomly chooses live node to forward request. Slave will forward reqeuest to its master. Other features are same as redis cluster. So I suppose no **MOVED** response in Azure's normal case?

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
4. Magic happens in the step. Lettuce select one view based on total live nodes. And before that, it shuffled the views and sorted the view by decreasing live nodes count. Both view has same live nodes count, leading us to 2 senarioes randomly.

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
   - The recover time is at least master reboot time https://github.com/lettuce-io/lettuce-core/issues/451
: https://github.com/lettuce-io/lettuce-core/issues/451

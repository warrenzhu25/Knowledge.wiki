### Background

When I test reconnect time of StackExchange.Redis(1.2.6) client to Azure redis cache, I encounter the following exception:

```
Unhandled Exception: System.NullReferenceException: Object reference not set to an instance of an object.
   at StackExchange.Redis.ServerEndPoint.get_LastException() in c:\code\StackExchange.Redis\StackExchange.Redis\StackExchange\Redis\ServerEndPoint.cs:line 103
   at StackExchange.Redis.ExceptionFactory.PopulateInnerExceptions(ServerEndPoint[] serverSnapshot) in c:\code\StackExchange.Redis\StackExchange.Redis\StackExchange\Redis\ExceptionFactory.cs:line 158
   at StackExchange.Redis.ExceptionFactory.NoConnectionAvailable(Boolean includeDetail, Boolean includePerformanceCounters, RedisCommand command, Message message, ServerEndPoint server, ServerEndPoint[] serverSnapshot) in c:\code\StackExchange.Redis\StackExchange.Redis\StackExchange\Redis\ExceptionFactory.cs:line 121
   at StackExchange.Redis.ConnectionMultiplexer.ExecuteSyncImpl[T](Message message, ResultProcessor`1 processor, ServerEndPoint server) in c:\code\StackExchange.Redis\StackExchange.Redis\StackExchange\Redis\ConnectionMultiplexer.cs:line 2010
   at StackExchange.Redis.RedisBase.ExecuteSync[T](Message message, ResultProcessor`1 processor, ServerEndPoint server) in c:\code\StackExchange.Redis\StackExchange.Redis\StackExchange\Redis\RedisBase.cs:line 81
   at StackExchange.Redis.RedisDatabase.StringGet(RedisKey key, CommandFlags flags) in c:\code\StackExchange.Redis\StackExchange.Redis\StackExchange\Redis\RedisDatabase.cs:line 1647
   at DotNet.ClientSamples.StackExchange.Redis.Benchmark.Benchmark.SimulateWorkload() in D:\GitHub\azure-redis-cache-samples\dotNet\ClientSamples\StackExchange.Redis\Benchmark\Benchmark.cs:line 57
   at DotNet.ClientSamples.StackExchange.Redis.Benchmark.Benchmark.Test(String[] args) in D:\GitHub\azure-redis-cache-samples\dotNet\ClientSamples\StackExchange.Redis\Benchmark\Benchmark.cs:line 24
   at DotNet.ClientSamples.StackExchange.Redis.Program.Main(String[] args) in D:\GitHub\azure-redis-cache-samples\dotNet\ClientSamples\StackExchange.Redis\Program.cs:line 8
```

Then I checked the code of ServerEndPoint.cs

```csharp
        internal Exception LastException
        {
            get
            {
                var tmp1 = interactive;
                var tmp2 = subscription;

                //check if subscription endpoint has a better lastexception
                if (tmp2 != null && tmp2.LastException != null) // line 103
                {
                    if (tmp2.LastException.Data.Contains("Redis-FailureType") && !tmp2.LastException.Data["Redis-FailureType"].ToString().Equals(ConnectionFailureType.UnableToConnect.ToString()))
                    {
                        return tmp2.LastException;
                    }
                }
                return tmp1?.LastException;
            }
        }
```

But I think line 103 shouldn't throw such exception, so I suppose the line number in stacktrace is inaccurate. I confirmed from this (https://stackoverflow.com/questions/37072185/wrong-line-numbers-in-stack-trace). The next thing I want to do is to find out which line really caused the exception. I used (dotPeek)[], which can decompile the dll. The decompiled source code is as below:

```csharp
    internal Exception LastException
    {
      get
      {
        PhysicalBridge interactive = this.interactive;
        PhysicalBridge subscription = this.subscription;
        if (subscription != null && subscription.LastException != null && subscription.LastException.Data.Contains((object) "Redis-FailureType") && !subscription.LastException.Data[(object) "Redis-FailureType"].ToString().Equals(ConnectionFailureType.UnableToConnect.ToString()))
          return subscription.LastException;
        if (interactive == null)
          return (Exception) null;
        return interactive.LastException;
      }
    }
```

We can see from this the compiler combines two if conditions into one. So I add following output to help me debug

```csharp
                try
                {
                    if (tmp2 != null && tmp2.LastException != null)
                    {
                        if (tmp2.LastException.Data.Contains("Redis-FailureType") && !tmp2.LastException
                                .Data["Redis-FailureType"].ToString()
                                .Equals(ConnectionFailureType.UnableToConnect.ToString()))
                        {
                            return tmp2.LastException;
                        }
                    }
                }
                catch (NullReferenceException)
                {
                    if (tmp2 == null)
                    {
                        Console.WriteLine("tmp2 is null");
                    } else if (tmp2.LastException == null)
                    {
                        Console.WriteLine("tmp2.LastException is null");
                    } else if (tmp2.LastException.Data["Redis-FailureType"] == null)
                    {
                        Console.WriteLine("tmp2.LastException.Data is null");
                    }
                }
```

The first two if conditions seems unnecessary, but I put it here in case there're some strange reasons I haven't thought of. Then I rerun the test, and luckily, I got the third condition is true. Then I changed the log, intuitively, nobody would set a value into null.

```csharp
Console.WriteLine("tmp2.LastException.Data is null and {0}", tmp2.LastException.Data);
```
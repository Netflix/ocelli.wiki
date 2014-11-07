Partitioning allows for hosts in a load balancer to be partitioned into multiple load balancers such that each sub load balancer only serves traffic to the hosts it owns.  Partitioning can be used to create data aware clients as well as API aware clients.  Data aware clients can be used when communicating with a database or services that partitions or shards data.  API aware clients are used when the target pool of servers support different and overlapping API's.

Given an existing load balancer partitions can be created simply by providing a partition function.

```java
public class Host {
   List<String> shards;
}
```

```java
PartitionedLoadBalancer<Host, Client, String> plb
  = loadBalancer.partition(host -> Observable.from(host.shards))
plb.initialize();
```

Operations may now be 'executed' on any client from the shard.

```java
plb.get("shard1")
   .select()
   .concatMap(theOperation)
   .subscribe(responseHandler);
```
Traditional load balancers are difficult to configure and tend to only solve a subset of the full resiliency and fault tolerance problem.  Ocelli provides the means to construct a complex load balancer that is composed of smaller easy to reason parts that assemble a robust and configuration free solution.  By configuration free we mean that configuration is restricted to policies rather than magical numbers.

```java
final LoadBalancer<HttpClientHolder<ByteBuf, ByteBuf>> lb =
    ChoiceOfTwoLoadBalancer.from(
        discovery
            .subscribe("serviceName")
            .lift(MembershipFailureDetector.<HttpClientHolder<ByteBuf, ByteBuf>>builder()
                .withFailureDetector(new RxNettyFailureDetector<ByteBuf, ByteBuf>())
                .build()),
        RxNettyMetrics.lowestAverageLatency()
    );
```

```java
final BackupRequestExecutionStrategy<HttpClientHolder<ByteBuf, ByteBuf>> execution = BackupRequestExecutionStrategy
    .builder(lb)
    .withBackupTimeout(RxNettyPoolMetrics.latencyPercentile(poolListener), TimeUnit.MILLISECONDS)
    .withLimiter(Limiters.exponential(0.90, 20))
    .build();
```

## Limiting number of servers

## Selecting the best performing server

## Hiccups, latency spikes and dead servers

## Failure detection

## Circuit breakers

## Fallbacks
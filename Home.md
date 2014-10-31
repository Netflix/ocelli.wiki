Welcome to the RxLoadBalancer wiki!

The following is a living list of requirements and design philosophies used to drive the development of this project.

## Guidelines/Design Philosophy
* Minimize or eliminate table (map) lookup.
* Abstract various components of the load balancer so they can be customized separately
* Configuration free or minimal configuration
* Policy driven approach to load balancer behaviors
* Design should allow for robust simulations 
* Simplified retries - The retry count is left to the caller and uses the Rx retry() function
* Custom mapping function from error response (i.e. not a socket error) to exception: Response -> Throwable

## Timeouts
* Should the load balancer care about timeouts?  Or should it simply react to errors and timeouts from the Client
* Connect vs. read timeouts

## Retry
* Policy to determine which exception is retryable : Throwble -> Boolean
* Retry on same server
* Retry on 'next' server
* Retry with backoff

## Load Balancing Strategies To implement
* Round robin
* Weighted round robin 
* Random weighted 

## Host prioritization
* Least number of pending operations
* Highest throughput

## Features to consider
* Pin operations to a specific server : this could be accomplished by performing all operations within the same operation callback
* Max total connections
* Zone stickiness (prefer hosts in same zone as traffic to them is cheaper)
* Prime connections

## Connection pool partitioning
Connection pool partitioning is a broad topic covering consistent hashing, sharding and fallback policies of connection pools with support for shared hosts.  Each of these scenarios can easily be implemented using several connection pools that are linked together for an operation using standard RxJava functions.  Note that the connection pools will likely share a single HostClientConnector so that Client may be shared.

### Fallback (ex. VIP cascading)
The fallback use case is used where operations are to be performed on a subset of hosts but when none are available a different subset is used.  Examples of this can be preference for nodes in one rack but fallback to hosts in another rack.

```java
Observable<Client> rackA = ...;
Observable<Client> rackB = ...;
Observable<Client> rackC = ...;

rackA()                   // Prefer hosts from rack A
  .concatWith(rackB)      // Switch to rack B if rack A has no hosts
  .concatMap(operation)   // Perform the operation 
  .subscribe(handler);    // Handle the response
```

### Consistent Hashing
Consistent hashing is normally used by distributed data stores to partition data across multiple nodes.  With consistent hashing each node 'owns' a range of tokens in a finite token space.  Furthermore, replication strategies are applied to ensure that data is replicated on neighboring nodes.  Cassandra, for example, arranges nodes in a ring where each node also contains the data for the next 2 adjacent nodes (assuming replication factor of 3).

```java
Observable<Client> tokenRange = ClientHasher.clientsForRange();
tokenRange
   .concatMap(operation)
   .subscribe(handler);
```

### Sharding

## Writing a client

RxLoadBalancer expects the 'client' to drive all metrics gathering.

### Client connector
```java
public class FooClientConnector implements HostClientConnector<FooAddress, FooClient> {
    @Override
    public Observable<FooClient> call(FooAddress host, final Action1<ClientEvent> actions, Observable<Void> signal) {
        final Stopwatch sw = Stopwatch.createStarted();
        actions.call(ClientEvent.connectStart());
        return connect(host)
                .doOnEach(new Observer<TestClient>() {
                    @Override
                    public void onCompleted() {
                    }

                    @Override
                    public void onError(Throwable e) {
                        actions.call(ClientEvent.connectFailure(sw.elapsed(TimeUnit.MILLISECONDS), TimeUnit.MILLISECONDS, e));
                    }

                    @Override
                    public void onNext(TestClient t) {
                        actions.call(ClientEvent.connectSuccess(sw.elapsed(TimeUnit.MILLISECONDS), TimeUnit.MILLISECONDS));
                    }
                });
    }
}
```
### Client operation executor

```java
public class FooClient {  
    private final Action1<ClientEvent> actions;
    
    public TestClient(Action1<ClientEvent> actions) {
        this.actions = actions;
    }
    
    public Observable<Response> execute(Request request) {
        final Stopwatch sw = Stopwatch.createStarted();
        actions.call(ClientEvent.requestStart());

        return 
            submit(request)
            .doOnEach(new Observer<Response>() {
                @Override
                public void onCompleted() {
                }

                @Override
                public void onError(Throwable e) {
                    actions.call(ClientEvent.requestFailure(sw.elapsed(TimeUnit.MILLISECONDS), TimeUnit.MILLISECONDS, e));
                }

                @Override
                public void onNext(String t) {
                    actions.call(ClientEvent.requestSuccess(sw.elapsed(TimeUnit.MILLISECONDS), TimeUnit.MILLISECONDS));
                }
            });
    }
}
```

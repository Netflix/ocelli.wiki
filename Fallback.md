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

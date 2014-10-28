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

## Load Balancing Strategies To implement
* Round robin
* Weighted round robin 
* Random weighted 

## Host prioritization
* Least number of pending operations
* Highest throughput

## Features to consider
* Consistent hashing
* VIP cascading
* Pin operations to a specific server : this could be accomplished by performing all operations within the same operation callback
* Max total connections
* Zone stickiness (prefer hosts in same zone as traffic to them is cheaper)
* Prime connections
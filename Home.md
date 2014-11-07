# Full documentation

RxLoadBalancer is a reactive implementation of a client side load balancer with support for
1. Streaming source of host membership
2. Pluggable load balancing algorithms (round robin, weighted round robin)
3. Pluggable statistics and failure detection
4. LoadBalancer partitioning

# What does it do?
TODO

# Hello world
TODO

# Binaries
TODO

# Build

# Bugs and feedback

The following is a living list of requirements and design philosophies used to drive the development of this project.

## Guidelines/Design Philosophy
* Minimize or eliminate table (map) lookup.
* Abstract various components of the load balancer so they can be customized separately
* Configuration free or minimal configuration
* Policy driven approach to load balancer behaviors
* Design should allow for robust simulations 
* Simplified retries - The retry count is left to the caller and uses the Rx retry() function
* Custom mapping function from error response (i.e. not a socket error) to exception: Response -> Throwable

## Features to consider
* Pin operations to a specific server : this could be accomplished by performing all operations within the same operation callback
* Max total connections
* Zone stickiness (prefer hosts in same zone as traffic to them is cheaper)
* Prime connections


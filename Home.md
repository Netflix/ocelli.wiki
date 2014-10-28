Welcome to the RxLoadBalancer wiki!

The following is a living list of requirements and design philosophies used to drive the development of this project.

## Guidelines/Design Philosophy
* Minimize or eliminate table (map) lookup.
* Abstract various components of the load balancer so they can be customized separately
* Configuration free or minimal configuration
* Policy driven approach to load balancer behaviors
* Design should allow for robust simulations 

## Load Balancing Strategies To implement
* Round robin
* Weighted round robin 
* Random weighted 

## Host prioritization
* Least number of pending operations
* Highest throughput



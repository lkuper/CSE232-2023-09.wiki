# Discussion for: Robbert van Renesse and Fred B. Schneider, "Chain Replication for Supporting High Throughput and Availability" (OSDI 2004)

## Paper overview

In this paper, the authors propose chain replication for storage services that need query and update mechanisms. This authors address the issue of achieving high throughput while maintaining availability in a storage service. In chain replication, nodes are arranged in a chain with a head and a tail. The writes are passed through this chain without affecting the performance of reads. The authors provide a great evaluation of the protocol and also compare it with other protocols such as primary/backup. One of the shortcomings of this protocol is that latency is poor because the writes must travel the entire length of the chain in series, while in primary-backup the replication can be done in parallel. 


## Discussion questions

### Q1

A couple of reading responses noted that in chain replication, updates may be *non-deterministic*.  In particular, Section 3 of the paper says:

> Note that some redundant computation associated with the *t*-1 servers is avoided in chain replication because the new value is computed once by the head and then forwarded down the chain, so each replica has only to perform a write. This forwarding of state changes also means update can be a non-deterministic operation -- the non-deterministic choice is made once, by the head.

This approach is known as _passive replication_: compute the result of an operation on one replica, and then forward the result of the operation to other replicas.  A alternative would be to forward the actual operation to be done and then do the computation individually on each replica. This alternative approach is known as _active replication_.

Under what circumstances do you think passive replication would be better?  Under what circumstances would active replication be better?  Discuss with your group.

#### Discussion summary for Q1

Passive: 
- When we have a heavy, costly computation that could cause high latency, it would be better to do it once at the head and forward the result than to forward the operation across the chain.
- When availability is a high priority, and hence we want more servers to be free.
- When the network bandwidth is low, better to send computed result from the head.
- When strong consistency is required - all writes go through the primary to be sequenced before going to replicas.


Active:
- When data is very secure, better to let each sever handle computation on their own.
- When we want to maintain accuracy of the operation by not carrying forward the error in computation at a given replica.  
- When writes are frequent - spreading write load across replicas improves performance.


### Q2

*(Contributed by Hamza Shahzad)* 

Chain replication can be a bit slow if the chain is large, especially during writes. One way to improve its speed could be for the head to broadcast the update, and for all the middle nodes to broadcast a commit message to the tail, once they are done, and for the tail to tell the head that everyone has committed, once it has received all the commit messages from all the nodes. Would this be more efficient than the normal chain replication approach? Are there any caveats to this approach?

*Lindsey adds:*

Take a look at Figure 2 of the [RADOS paper](https://ceph.io/assets/pdfs/weil-rados-pdsw07.pdf), which illustrates splay replication, which sounds a lot like Hamza's suggestion.  How, specifically, do you think splay replication might improve on chain replication and primary-backup replication?

#### Discussion summary for Q2


1. This method would decrease latency due broadcasting to all middle nodes, but we lose out on the consistency guarantee of the original method. A caveat to this is that the tail needs to wait on all the middle nodes' commit messages before sending an ack, which can incur wait time overhead. Though, in the class discussion, it was brought up that the parallelism of the middle nodes sending their commit messages to the tail could make up for this. Also, what happens when the tail fails? We need the head and tail to be dependable.
2. The broadcasting to the middle nodes is an improvement from chain replication due to the potential reduction in time to process updates in each node. The tail can quickly confirm the commit once it receives all commit messages, potentially speeding up the acknowledgment process to the head.

In both the proposed method and splay replication, the broadcast mechanism increases system complexity, requiring careful handling of order, failures, and the broadcast process. Broadcasting updates and commit messages require meticulous attention to consistency and ordering to is needed ensure updates are applied correctly on all nodes. Also, parallel message broadcasting enhances performance, but raises network traffic, posing potential issues in scenarios with limited bandwidth or high contention.

It should be noted that in the proposed methods, only writes would be faster. Queries, which are requested directly to the tail, would take the same amount of time.

### Q3

The paper says, "Our current prototype is intended primarily for use in relatively homogeneous LAN clusters."  Why does the paper include this caveat?  "Relatively homogeneous LAN clusters" as opposed to what?  Explain your reasoning.

#### Discussion summary for Q3


Working in "relatively homogeneous LAN clusters" means we can assume each node has similar computing power and that communication between nodes will have low latency. This is opposed to if we were to do this in a WAN network, the process of communicating along the chain of servers (which could be across the world) would take a long time. This makes providing strong consistency very costly and slow.

## Errata

Typos or other issues found in the paper:

N/A

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

N/A

# Discussion for: Robbert van Renesse and Fred B. Schneider, "Chain Replication for Supporting High Throughput and Availability" (OSDI 2004)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

A couple of reading responses noted that in chain replication, updates may be *non-deterministic*.  In particular, Section 3 of the paper says:

> Note that some redundant computation associated with the *t*-1 servers is avoided in chain replication because the new value is computed once by the head and then forwarded down the chain, so each replica has only to perform a write. This forwarding of state changes also means update can be a non-deterministic operation -- the non-deterministic choice is made once, by the head.

This approach is known as _passive replication_: compute the result of an operation on one replica, and then forward the result of the operation to other replicas.  A alternative would be to forward the actual operation to be done and then do the computation individually on each replica. This alternative approach is known as _active replication_.

Under what circumstances do you think passive replication would be better?  Under what circumstances would active replication be better?  Discuss with your group.

#### Discussion summary for Q1

[TODO for scribes]

### Q2

*(Contributed by Hamza Shahzad)* 

Chain replication can be a bit slow if the chain is large, especially during writes. One way to improve its speed could be for the head to broadcast the update, and for all the middle nodes to broadcast a commit message to the tail, once they are done, and for the tail to tell the head that everyone has committed, once it has received all the commit messages from all the nodes. Would this be more efficient than the normal chain replication approach? Are there any caveats to this approach?

*Lindsey adds:*

Take a look at Figure 2 of the [RADOS paper](https://ceph.io/assets/pdfs/weil-rados-pdsw07.pdf)), which illustrates splay replication, which sounds a lot like Hamza's suggestion.  How, specifically, do you think splay replication might improve on chain replication and primary-backup replication?

#### Discussion summary for Q2

[TODO for scribes]

### Q3

The paper says, "Our current prototype is intended primarily for use in relatively homogeneous LAN clusters."  Why does the paper include this caveat?  "Relatively homogeneous LAN clusters" as opposed to what?  Explain your reasoning.

#### Discussion summary for Q3

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

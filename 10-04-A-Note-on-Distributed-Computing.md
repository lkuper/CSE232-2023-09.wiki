# Discussion for: Jim Waldo et al., "A Note on Distributed Computing" (1994)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1: Easy warm-up question

What do Waldo et al. say are the major differences between local computing and distributed computing? Which of these differences do they say is most fundamental? Which do they say is least fundamental?

#### Discussion summary for Q1

[TODO for scribes]

### Q2: What makes a system "genuinely distributed"?

At the end of section 6 of the paper, Waldo et al. write:

> The way NFS has dealt with partial failure has been to informally require a centralized resource manager (a system administrator) who can detect system failure, initiate resource reclamation and insure system consistency. But by introducing this central resource manager, one could argue that NFS is no longer a genuinely distributed application.

Do you agree with the argument that the introduction of a "central resource manager" means that NFS is not really a distributed application?  Why or why not?

#### Discussion summary for Q2

[TODO for scribes]

### Q3: Is distributed memory access still as much of a problem today?

This is two related questions:

*(Contributed by Jacob Sanders)* This paper explains the differences in memory access between local and distributed systems. Locally, your system has direct memory access because it’s physically connected to the system processor. In contrast, in a distributed system, memory may be located on another system, and access to data is subject to network operations. With modern advances in computer networks and distributed systems, could memory access in a distributed system be as fast as accessing it locally today?

*(Contributed by Yinzhe Zhang)* I have a problem related to the memory access part: Nowadays, there is a technology called "RDMA," AKA Remote direct memory access. I'd really like to know if this technique can solve the problem raised in the article about memory access. If so, what other problems might it cause? If not, why?

#### Discussion summary for Q3

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

# Discussion for: Jim Waldo et al., "A Note on Distributed Computing" (1994)

## Paper overview

"A Note on Distributed Computing" defines unique differences between local and distributed systems, primarily partial failures, concurrency, latency, and memory access problems. The paper argues that because of these differences it is best to consider local and distributed application development as seperate and that the developer should make different design choices based on their application.

## Discussion questions

### Q1: Easy warm-up question

What do Waldo et al. say are the major differences between local computing and distributed computing? Which of these differences do they say is most fundamental? Which do they say is least fundamental?

#### Discussion summary for Q1

The major differences are laid out clearly in the paper as: Latency, Memory Access, Partial Failure, and Concurrency. 

There was general concensus among the class that partial failure was the most fundamental difference between local and distributed computing due to it's intrinsic tie to distributed systems. This failure type is for the most part nonexistent within local computing which either has success or complete failure. Partial failures are difficult in terms of finding the origin of the problem and how it can be resolved. 

While the majority opinion was that Partial Failure is the most fundamental difference, an argument was made by some however that Concurrency should be considered equally as fundamental. While Concurrency does to an extent also present itself in local computing, Prof. Kuper noted that Partial Failure and Concurrency both make each other a lot worse, and the interaction of these two combined problems is what makes Distributed Systems as complicated and difficult to work with as they are.

Regarding the least fundamental difference, the majority opinion was that latency is the obvious candidate since it is a problem that needs to be addressed most frequently by both local and distributed systems. However, one team made the point that due to how little of a problem Memory Access is nowadays (for example, with RDMA), that it should take the bottom slot instead due to lack of impact.


### Q2: What makes a system "genuinely distributed"?

At the end of section 6 of the paper, Waldo et al. write:

> The way NFS has dealt with partial failure has been to informally require a centralized resource manager (a system administrator) who can detect system failure, initiate resource reclamation and insure system consistency. But by introducing this central resource manager, one could argue that NFS is no longer a genuinely distributed application.

Do you agree with the argument that the introduction of a "central resource manager" means that NFS is not really a distributed application?  Why or why not?

#### Discussion summary for Q2

Waldo's claim that the introduction of a "central resource manager" (CRM) makes a system no longer "*genuinely* distributed" was a controversial statement in the discussion and there were good points made on both sides of the argument.

On the side agreeing with Waldo, the introduction of the CRM introduces a single point of failure depending on on the control access allocated to the role, and that the general concept of centralization goes against the principles of distributed systems. A potential solution to this was discussed in class, where if the system could dynamically re-establish a new CRM in case the original one fails, then it would be more in line with the idea of a distributed system; but then what would be in charge of that, a CRM of CRMs?

On the side disagreeing with Waldo however, one main talking point was that we define a Distributed System as a system of individual parts which can either be remote and/or local, and the introduction of a CRM does not change the fact that components are remote, and the problems inherent to a remote system will still exist. This position appeared to be the class concensus.

A middle-ground was also proposed, in which the CRM could be considered external to the distributed system that it was monitoring, as opposed to being considered as a part of it. This would depend on implementation however.

Finally, Prof. Kuper emphasized how Distributed Systems and Decentralized Systems differ, and that Decentralized Systems in which no one component is in charge, are just a subset of Distributed Systems. Distributed systems are supposed to accept partial failure, and the existence of a single point of failure does not voilate this.

### Q3: Is distributed memory access still as much of a problem today?

This is two related questions:

*(Contributed by Jacob Sanders)* This paper explains the differences in memory access between local and distributed systems. Locally, your system has direct memory access because it’s physically connected to the system processor. In contrast, in a distributed system, memory may be located on another system, and access to data is subject to network operations. With modern advances in computer networks and distributed systems, could memory access in a distributed system be as fast as accessing it locally today?

*(Contributed by Yinzhe Zhang)* I have a problem related to the memory access part: Nowadays, there is a technology called "RDMA," AKA Remote direct memory access. I'd really like to know if this technique can solve the problem raised in the article about memory access. If so, what other problems might it cause? If not, why?

#### Discussion summary for Q3

There was broad concensus during discussion that, while processing speed has improved, the speed of light hasn't changed, therefore there is a natural upper bound to the access speeds of systems distributed geographically. Due to the constraints of physics, memory access over a distributed system will always incur additional latency on top of the already existing memory access times for both a local or distributed machine.

The introduction of a new technology "RDMA" (Remote Direct Memory Access) allows systems to, as the acronym states, directly access memory from remote computers by bypassing the kernel, cache, etc, and make requests straight on the memory bus. While this technology could substantially speed up memory access, there is still the issue mentioned above and additional barriers when configuring this technology that being different memory architechtures & mappings for different machines and how these different systems would coordinate such discrepencies. It also unknown if this technology can support address-space-relative memory access.

On the topic of RDMA, a counterpoint was brought up that one could theoretically access the memory of a distributed system faster than you could the disk of a local system, assuming the latency added to network speeds was smaller than the latency added due to disk access time.
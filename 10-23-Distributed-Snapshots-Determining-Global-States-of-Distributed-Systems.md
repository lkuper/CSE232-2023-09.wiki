# Discussion for: K. Mani Chandy and Leslie Lamport, "Distributed Snapshots: Determining Global States of Distributed Systems" (TOCS, 1985)

## Paper overview

This paper tackles the problem of detecting stable properties of distributed systems. Stable properties are properties that, once satisfied, remain true forever. Useful properties in practice, such as deadlock and termination, fall into this category. To check stable properties, we need a way to capture a global snapshot of a distributed program in a causally consistent manner. This paper models distributed systems as a set of processes (expressed as state machines) and FIFO channels. Then, it presents an algorithm to capture global snapshots using marker messages and proves that the algorithm captures a state that is both reachable from the start of the algorithm and to the conclusion of the algorithm. They provide proof and state that the snapshot is sufficient to read stable properties.

## Discussion questions

### Q1

*Contributed by Shun Kashiwa*

The authors state that “the global-state-detection algorithm is to be superimposed on the underlying computation.” In particular, the algorithm described in this paper runs while the application is still running. This reminds me of garbage collection in programming languages. While some languages have non-stop GC, many programming languages employ the “stop-the-world” approach, in which the execution of the program is stopped during garbage collection. Can we think of a “stop-the-world” distributed snapshot algorithm in which we allow the application to stop operating, perhaps to reduce the number of required marker messages?

#### Discussion summary for Q1

One approach would be to have one "master" process that determines when to take a snapshot and sends a marker to all other processes. Upon receiving the marker message, the processes halt execution, take a snapshot, and possibly send it back to the process that initiated the snapshot. We can probably use atomic broadcast as a building block. This approach would need less than $O(n^2)$ marker messages (which is required by Chandy-Lamport), but as a consequence, only one process can initiate the algorithm. This means that we lose all the advantages of Chandy-Lamport discussed in Q2.

### Q2

In section 3.3 of the paper, Chandy and Lamport say, "The algorithm can be initiated by **one or more** processes, each of which records its state spontaneously, without receiving markers from other processes." (Emphasis mine.)  Consider the example run of the algorithm that we walked through in class last time.  In our example, P1 initiated the algorithm.  Walk through the example and convince yourself that we would still have a consistent snapshot if P2 also independently decided to initiate the algorithm at around the same time.  Why is it important and useful that more than one process can initiate the algorithm at once?

#### Discussion summary for Q2

It is important that more than one process can initiate the algorithm because otherwise, there would be a need for some synchronization between the processes so that only one process can initiate the snapshot and no other processes can. In class discussion before, a similar situation arose in ["Lightweight Causal and Atomic Group Multicast"](https://github.com/lkuper/CSE232-2023-09/wiki/10-18-Lightweight-Causal-and-Atomic-Group-Multicast) to ensure total ordering of events, which proposed the use of "token holder" to let one node order concurrent events. This ultimately leads to the consensus problem and introduces unnecessary complexity to the algorithm. Chandy-Lamport, on the other hand, is decentralized, as any process can start the algorithm concurrently. Also, if multiple processes start the algorithm simultaneously (for example, by programming all processes to start snapshotting at a specific time), it might result in a faster termination.

### Q3

This paper proposed the first snapshot algorithm for distributed computations in 1985.  In the years that followed, many other snapshot algorithms were proposed, some of which make use of different assumptions than Chandy and Lamport's.  A [1995 survey paper](https://iopscience.iop.org/article/10.1088/0967-1846/2/4/005/pdf) discusses a variety of snapshot algorithms.  Take a very brief look at the survey paper and how it is organized.  Based on the survey paper's organization, how do the authors suggest categorizing snapshot algorithms?

#### Discussion summary for Q3

The survey paper organizes other snapshot algorithms by the properties required for the underlying channels. Chandy-Lamport assumed the channels to provide FIFO delivery. Some algorithms ask for weaker delivery guarantees; for example, algorithms presented in Helary, 1989 and Lai-Yang, 1987 work on non-FIFO channels. On the other hand, some algorithms ask for stronger guarantees from the channels. For example, Acharya-Badrinath 1992 and Alagar-Venkatesan 1993 require causal delivery support. 

## Errata

Typos or other issues found in the paper:

N/A

## Other

Any interesting points or questions from the group discussion that didn't fit
above:



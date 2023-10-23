# Discussion for: K. Mani Chandy and Leslie Lamport, "Distributed Snapshots: Determining Global States of Distributed Systems" (TOCS, 1985)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

*Contributed by Shun Kashiwa*

The authors state that “the global-state-detection algorithm is to be superimposed on the underlying computation.” In particular, the algorithm described in this paper runs while the application is still running. This reminds me of garbage collection in programming languages. While some languages have non-stop GC, many programming languages employ the “stop-the-world” approach, in which the execution of the program is stopped during garbage collection. Can we think of a “stop-the-world” distributed snapshot algorithm in which we allow the application to stop operating, perhaps to reduce the number of required marker messages?

#### Discussion summary for Q1

[TODO for scribes]

### Q2

In section 3.3 of the paper, Chandy and Lamport say, "The algorithm can be initiated by **one or more** processes, each of which records its state spontaneously, without receiving markers from other processes." (Emphasis mine.)  Consider the example run of the algorithm that we walked through in class last time.  In our example, P1 initiated the algorithm.  Walk through the example and convince yourself that we would still have a consistent snapshot if P2 or P3 also independently decided to initiate the algorithm at around the same time.  Why is it important and useful that more than one process can initiate the algorithm at once?

#### Discussion summary for Q2

[TODO for scribes]

### Q3

This paper proposed the first snapshot algorithm for distributed computations in 1985.  In the years that followed, many other snapshot algorithms were proposed, some of which make use of different assumptions than Chandy and Lamport's.  A [1995 survey paper](https://iopscience.iop.org/article/10.1088/0967-1846/2/4/005/pdf) discusses a variety of snapshot algorithms.  Take a very brief look at the survey paper and how it is organized.  Based on the survey paper's organization, how do the authors suggest categorizing snapshot algorithms?

#### Discussion summary for Q3

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

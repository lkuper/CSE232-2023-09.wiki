# Discussion for: Leslie Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System" (CACM 1978)

## Paper overview

This paper highlights the significance of the concept of the "happened before" relationship in distributed systems. It introduces a "logical clock", which in turn defines a partial ordering of the events.
Then, a special system implementation is introduced in order to totally order the events. This algorithm can solve the synchronization problem.

## Discussion questions

### Q1

This paper has a section called "Ordering the Events Totally" that contains several distinct ideas.  If you were to insert a few more section headings to break up this section into chunks and make the paper easier to digest, what would those headings be?

#### Discussion summary for Q1

The layout of that section is indeed confusing and would read better if broken into its components. We agreed discussion that the section can be subdivided into the following topics: 

(1) The introduction of total ordering
(2) The application of total ordering
(3) How to develop a total ordering given a partial ordering
(4) Using state machines to solve synchronization problems.

During discussion, another way of splitting the content was proposed, this being to split between theory and implementation.

### Q2

*Contributed by Sanya Srivastava* The paper mentions that the total ordering relation depends upon the system of clocks and is not unique, unlike the partial order, which is unique. I fail to understand why the order of events given by total ordering is not unique and why does it depend upon the choice of clocks. What makes partial ordering unique, and why doesn't the same choice of clocks affect this? Also, what does "choice" of clocks mean in this context? If different clocks yield different total ordering relations, how can we determine the correct ordering? Are all of the orderings assumed to be correct?

#### Discussion summary for Q2

On the non-uniqueness of a total ordering, during discussion we determined the important component is that total orderings contain arbitrary orderings of concurrent events. Given with Lamport clocks we can't determine the order of concurrent events, these events can appear in any order when generating a total order.

Concurrent events exist in the first place due to the sender-receiver mechanism described in Lamport's paper, we only know some events happed before some other events. 
But there are also some events that are just concurrent or independent, meaning they can have multiple correct orders.
In this case, the total ordering is not unique. The Clock refers to the logical clock.

Partial ordering is unique as it focuses on causal event relationships, whereas total ordering uses clock systems like Lamport clocks to sequence all events, leading to potentially varied but correct sequences. While partial ordering strictly follows causality, total ordering seeks clarity in ambiguities left by the partial order.

Most of the discussion for this question centered around the "correctness" of different total orders. One side of the argument noted that due to disagreements between total orders, processes could desynchronize, and therefore not all total orders are correct. On the other side of the argument, it was noted that all total orders in isolation could be considered correct, as each one correctly represents a consistent causal ordering. The ultimate outcome of this portion of the discussion was that while all total orderings  in isolation are correct, it's critically important that all processes in a distributed system agree on the same total ordering.

### Q3

*Contributed by Donnie Stewart, a former CSE232 student* The first paper reading in this class by Waldo et al. covered several fundamental differences between local and distributed systems. Which of these differences were also highlighted in this paper and accounted for in Lamport's proposed algorithms (for logical clocks, mutual exclusion, etc.)? Which were left out? How do the problems that were left out affect how Lamport's proposals can be implemented in practice?

#### Discussion summary for Q3

The first paper highlights the following intrinsic differences of distributed system: (1) Latency; (2) Memory Access; (3) Partial Failure; (4) Concurrency.

On latency, Lamport brings up the topic of latency in the example of total ordering v.s. central scheduling process

On mutual exclusion, mutual exclusion itself can be considered a memory access problem. If one process has claimed a certain memory address, other processes cannot claim it. Resolving his is one of the potential applications of total ordering.

Of the four main paper topics, Concurrency is the most relevant for this paper, because without concurrency, there is no synchronization. Determining the order of events happed on multiple machines is a concurrency problem.

Finally, as for partial failure, the paper said it is beyond the scope. 

### Q4 (optional, if you have time)

Decades after this paper was published, Lamport [wrote](http://lamport.azurewebsites.net/pubs/pubs.html#time-clocks):

> So, I wrote this paper, which is about how to implement an arbitrary distributed state machine.  As an illustration, I used the simplest example of a distributed system I could think of--a distributed mutual exclusion algorithm. 
> 
> This is my most often cited paper.  Many computer scientists claim to have read it.  But I have rarely encountered anyone who was aware that the paper said anything about state machines.  People seem to think that it is about either the causality relation on events in a distributed system or the distributed mutual exclusion problem.  People have insisted that there is nothing about state machines in the paper.  I've even had to go back and reread it to convince myself that I really did remember what I had written.

My experience matches Lamport's: the stuff about state machines is not the part of the paper that most readers seem to remember!  Why do you think this is the case?

#### Discussion summary for Q4 (if we get to it)

There was minimal discussion on this, but it was noted that this section was hard to find for two obvious reasons. First, this section was crammed between two major portions of the paper, and it only stood out during this reading because we stopped before the physical clocks section. Second is that this portion of the paper didn't get its own heading, which was pointed out during question 1.

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

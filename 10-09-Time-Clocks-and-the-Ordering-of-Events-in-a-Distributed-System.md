# Discussion for: Leslie Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System" (CACM 1978)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

This paper has a section called "Ordering the Events Totally" that contains several distinct ideas.  If you were to insert a few more section headings to break up this section into chunks and make the paper easier to digest, what would those headings be?

#### Discussion summary for Q1

[TODO for scribes]

### Q2

*Contributed by Sanya Srivastava* The paper mentions that the total ordering relation depends upon the system of clocks and is not unique, unlike the partial order, which is unique. I fail to understand why the order of events given by total ordering is not unique and why does it depend upon the choice of clocks. What makes partial ordering unique, and why doesn't the same choice of clocks affect this? Also, what does "choice" of clocks mean in this context? If different clocks yield different total ordering relations, how can we determine the correct ordering? Are all of the orderings assumed to be correct?

#### Discussion summary for Q2

[TODO for scribes]

### Q3

*Contributed by Donnie Stewart, a former CSE232 student* The first paper reading in this class by Waldo et al. covered several fundamental differences between local and distributed systems. Which of these differences were also highlighted in this paper and accounted for in Lamport's proposed algorithms (for logical clocks, mutual exclusion, etc.)? Which were left out? How do the problems that were left out affect how Lamport's proposals can be implemented in practice?

#### Discussion summary for Q3

[TODO for scribes]

### Q4 (optional, if you have time)

Decades after this paper was published, Lamport [wrote](http://lamport.azurewebsites.net/pubs/pubs.html#time-clocks):

> So, I wrote this paper, which is about how to implement an arbitrary distributed state machine.  As an illustration, I used the simplest example of a distributed system I could think of--a distributed mutual exclusion algorithm. 
> 
> This is my most often cited paper.  Many computer scientists claim to have read it.  But I have rarely encountered anyone who was aware that the paper said anything about state machines.  People seem to think that it is about either the causality relation on events in a distributed system or the distributed mutual exclusion problem.  People have insisted that there is nothing about state machines in the paper.  I've even had to go back and reread it to convince myself that I really did remember what I had written.

My experience matches Lamport's: the stuff about state machines is not the part of the paper that most readers seem to remember!  Why do you think this is the case?

#### Discussion summary for Q4 (if we get to it)

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

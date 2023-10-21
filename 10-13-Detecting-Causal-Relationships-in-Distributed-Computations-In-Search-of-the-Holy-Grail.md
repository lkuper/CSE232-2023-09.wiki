# Discussion for: Reinhard Schwarz and Friedemann Mattern, "Detecting Causal Relationships in Distributed Computations: In Search of the Holy Grail" (_Distributed Computing_, 1994)

## Paper overview

Despite considerable research efforts, developing a distributed system is challenging due to the inherent nondeterministic behavior of such systems. This arises from the difficulty in determining the causal relationships among events, which is necessary for ensuring that events are processed in a valid order. Therefore, the motivation of this paper is to propose approaches for analyzing causal relationships and related concepts, providing programmers with the means to construct mature distributed systems.

The key insight of this paper lies in the compilation of existing research results on causal relationships. Specifically, it analyzes an extension to Lamport clocks, a previous solution for ordering events, that was independently thought up by several different people.

The main contributions of the paper are:
1. Recaps the concept of  Lamport's time diagram with more accurate representation of causal relationships.
2. Shows an existing method for determining a partial ordering of messages using Lamport clocks
3. Discusses how Lamport clocks do not capture enough information to determine causality of a message, but are more practical than attaching the full causal history.
4. Extends Lamport clocks into vector clocks, which capture the causal history of the message without taking an unbounded amount of space.

## Discussion questions

### Q1

*Contributed by Zeyu Wang* The paper states in the beginning of section 2.2: “the algorithm is only of theoretical interest, because the size of the causal history sets is of the order of the total number of events that occur during the computation.” How does that statement hold? I fail to see why this straghtforward algorithm is insufficient, as expanding the causal history of another event by 1 event should not be too hard.

#### Discussion summary for Q1

While adding an event to a set may be cheap, this set would get very large over time. Having to include the entire set of events in all communications would clog up the network quickly. By the definition of causality, any event on a process causally depends on all prior events known to that process. Because of this, we can achieve the same effect of tracking all known events by just tracking the most recent event we know about on each process without weakening our causality tracking.

### Q2

*Contributed by Michael Soebroto* Since vector time clocks have a vector for each event, they would not scale well into larger distributed systems because each process would need to hold a vector the same size as the number of processes in the system. This suggests that using a vector for storing memory of order is not viable for larger distributed systems. Could there be a more efficient way of keeping all the vector information, or is using vectors for recording causal relationships impossible in said larger system? Could you have a system where each operation informs a central manager of its preceding events, and that part itself creates and stores the timestamps?

#### Discussion summary for Q2

To keep vector sizes small in a large system, we could break the processes into small groups and then designate group leaders. Group members would only need to track clocks for their fellow members, while group leaders would also need to track clocks for their fellow leaders. We could even have a multitiered system to prevent the list of group leaders from growing too large.

A central manager could be another solution, but that would create a single point of failure and would also not scale well. The central manager would actually provide a total ordering, which can be stronger than causality, but it's highly inefficient.

Another solution could be using a gossip protocol.

*Anne-Marie Kermarrec and Maarten van Steen. 2007. Gossiping in distributed systems. SIGOPS Oper. Syst. Rev. 41, 5 (October 2007), 2–7. https://doi.org/10.1145/1317379.1317381*
 
*https://en.wikipedia.org/wiki/Gossip_protocol*


### Q3

Section 1.2 of the paper says: 

> the notion of consistency in distributed systems is basically an issue of correctly reflecting causality.

Here, Schwarz and Mattern are using the word "consistency" to refer to the notion of _consistent global snapshots_, which we will discuss soon.  Unfortunately, "consistency" is a very overloaded term in distributed systems.  I can think of at least three or four ways in which the word "consistency" is used, and only some of them have to do with causality.

With your group, brainstorm ways in which you've heard the term "consistency" used in discussions of distributed systems, and what it means in those contexts (or, if you're not sure, what you *think* it  might mean).  Afterward, as a group, we'll try to sort out and nail down several distinct meanings.

#### Discussion summary for Q3

A few definitions:
 - Consistent/total ordering - all processes deliver messages in the same order
 - Replication consistency - processes which have copies of the same data agree on what that data is
     - Sequential consistency - every process observe an identical sequence of order. However, the ordering does not need to be the same as the real-time ordering
     - Strong consistency - always agree on most recent thing before returning it
     - Eventual consistency - will eventually agree on something
     - Causal consistency - will agree enough that no client can tell the difference, causally
 - Consistent snapshots - no missing causal dependencies
 - Consistent hashing - way of routing messages that does not change when processes enter and exit the system
 - Log consistency - Logs always accurately reflect order that messages were delivered

## Errata

Typos or other issues found in the paper:

None noted by scribes.

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

For a system with high churn (drop-in/drop-out), a vector clock may be a bad idea. For these systems we will often have some "permanent" systems which communicate using vector clocks. Any communication between "non-permanent" systems must be routed through a "permanent" system to provide an ordering. This solution could result in false causal dependencies, so for optimization purposes additional metadata may be used to identify which dependencies are actually needed.

Alternative solutions include using a hash table that expires entries after a certain amount of time without updates or only including the vector clock in some messages. The latter is more useful in gossip systems.
# Discussion for: Reinhard Schwarz and Friedemann Mattern, "Detecting Causal Relationships in Distributed Computations: In Search of the Holy Grail" (_Distributed Computing_, 1994)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

*Contributed by Zeyu Wang* The paper states in the beginning of section 2.2: “the algorithm is only of theoretical interest, because the size of the causal history sets is of the order of the total number of events that occur during the computation.” How does that statement hold? I fail to see why this straghtforward algorithm is insufficient, as expanding the causal history of another event by 1 event should not be too hard.

#### Discussion summary for Q1

[TODO for scribes]

### Q2

*Contributed by Michael Soebroto* Since vector time clocks have a vector for each event, they would not scale well into larger distributed systems because each process would need to hold a vector the same size as the number of processes in the system. This suggests that using a vector for storing memory of order is not viable for larger distributed systems. Could there be a more efficient way of keeping all the vector information, or is using vectors for recording causal relationships impossible in said larger system? Could you have a system where each operation informs a central manager of its preceding events, and that part itself creates and stores the timestamps?

#### Discussion summary for Q2

[TODO for scribes]

### Q3

Section 1.2 of the paper says: 

> the notion of consistency in distributed systems is basically an issue of correctly reflecting causality.

Here, Schwarz and Mattern are using the word "consistency" to refer to the notion of _consistent global snapshots_, which we will discuss soon.  Unfortunately, "consistency" is a very overloaded term in distributed systems.  I can think of at least three or four ways in which the word "consistency" is used, and only some of them have to do with causality.

With your group, brainstorm ways in which you've heard the term "consistency" used in discussions of distributed systems, and what it means in those contexts (or, if you're not sure, what you *think* it  might mean).  Afterward, as a group, we'll try to sort out and nail down several distinct meanings.

#### Discussion summary for Q3

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

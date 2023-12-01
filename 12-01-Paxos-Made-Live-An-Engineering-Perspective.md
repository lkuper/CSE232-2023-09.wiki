# Discussion for: Tushar Chandra, Robert Griesemer, and Joshua Redstone, “Paxos Made Live: An Engineering Perspective” (invited talk, PODC 2007)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

In section 4, the authors use slightly different terminology from "Paxos Made
Simple" to overview the Paxos algorithm. How can we map these concepts to the
terminology in "Paxos Made Simple"?

#### Discussion summary for Q1

[TODO for scribes]

### Q2

Section 6.2 of the paper describes a "database consistency check" and various
"inconsistency incidents" that have occurred.  But using Paxos for state machine replication ought to provide strong consistency, so what's going on here?

#### Discussion summary for Q2

[TODO for scribes]

### Q3

*(Contributed by Sicong Huang)*

To specify the two state machines as the core of the algorithm, the authors designed a state machine specification language and built a compiler to translate such specifications into C++. I wonder if the amount of complexity that come with it is justified? And how they made sure the compiler's correctness?

*(Lindsey adds:)* In your discussion about this, consider the pros and cons of designing a custom domain-specific language and compiler.  Why do you think the Chubby developers chose to do this (as described in section 6.1 of the paper)?  What are the benefits and drawbacks of their approach?

#### Discussion summary for Q3

[TODO for scribes]

### Q4

In section 6.3 of the paper, Chandra et al. write, "By their very nature, fault-tolerant systems try to mask problems. Thus they can mask bugs or configuration problems while insidiously lowering their own fault-tolerance." Give an example of how this might happen in Paxos or in another fault-tolerant system with which you are familiar (e.g., chain replication).

#### Discussion summary for Q4

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

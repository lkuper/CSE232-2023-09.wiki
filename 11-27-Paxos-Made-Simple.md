# Discussion for: Leslie Lamport, "Paxos Made Simple" (2001)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

Take a few minutes (no more than two or three) to skim through [the
original Paxos
paper](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) that
predated "Paxos Made Simple". Why do you think this paper was
considered so hard to understand that it warranted a simpler rewrite?

#### Discussion summary for Q1

[TODO for scribes]

### Q2

In section 2.4 of the paper, Lamport writes, "It’s easy to construct a scenario in which two proposers each keep issuing a sequence of proposals with increasing numbers, none of which are ever chosen." Draw a Lamport diagram illustrating such a scenario. (Try to do it without looking at the dueling-proposers diagram that we drew during lecture!)

#### Discussion summary for Q2

[TODO for scribes]

### Q3

*(Contributed by Brian Mak)*

It seems to me that even after a value has been chosen, a proposer can send another proposal with a higher proposal number and change the chosen value. Is this statement correct?

#### Discussion summary for Q3

[TODO for scribes]

### Q4 (if time)

In section 3 of the paper, Lamport writes: "Since failure of the leader and election of a new one should be rare events, the effective cost of executing a state machine command—that is, of achieving consensus on the command/value—is the cost of executing only phase 2 of the consensus algorithm."

Why does Lamport say that in this state-machine scenario, we only have to be concerned about the cost of phase 2?

#### Discussion summary for Q4 (if time)

[TODO for scribes]


## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

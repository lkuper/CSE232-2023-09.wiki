# Discussion for: Leslie Lamport, "Paxos Made Simple" (2001)

## Paper overview

The paper discusses a simplified version of the Paxos algorithm to achieve consensus in a distributed system. This paper aims to present the protocol instead of justifying its implementation based on results. The Paxos algorithm uses a set of learner nodes, acceptor nodes, and proposer nodes. Communication between these three kinds of servers is responsible for reaching consensus in the system. The communication happens through messages that contain the value to be accepted and a message ID. The proposer servers send a message to a set of acceptor servers that decide whether they want to accept or reject the proposal. This decision is influenced by any previous proposals they might have accepted. When the acceptors finally accept a proposal number, a message is sent to the distinguished learners, which propagates the message to the other learners.

In conclusion, consensus can be achieved through a two-stage majority-based approach: Prepare stage: Before voting, check whether a specific value has been agreed upon ( if it was chosen). Accept stage: Confirm the results through majority voting and let all learners learn. The paper also talks about how Paxos can be used many times to achieve consensus on values that come one after another.

## Discussion questions

### Q1

Take a few minutes (no more than two or three) to skim through [the
original Paxos
paper](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) that
predated "Paxos Made Simple". Why do you think this paper was
considered so hard to understand that it warranted a simpler rewrite?

#### Discussion summary for Q1

To explain the protocol, Lamport used an analogy of the Greek Parliament, introducing concepts like voting and ballots. Although it is a good analogy of how the protocol in a distributed system works, it is difficult to grasp and understand. The Greek Parliament terms and metaphors used make the paper considerably complicated. Additionally, he introduced a lot of mathematical notation and heavy proofs with little intuition other than the metaphor. The paper also lacks an intermediate explanation between the story and the practical usage of the algorithm, leading to a considerable gap. A well-defined structure is missing, which makes it challenging to understand the course of contents of the paper. Moreover, the original paper doesn’t discuss Computer Science until section 4. It’s long before the actual content, so readers have difficulty getting it.

### Q2

In section 2.4 of the paper, Lamport writes, "It’s easy to construct a scenario in which two proposers each keep issuing a sequence of proposals with increasing numbers, none of which are ever chosen." Draw a Lamport diagram illustrating such a scenario. (Try to do it without looking at the dueling-proposers diagram that we drew during lecture!)

#### Discussion summary for Q2

Two proposers (p1, p2) send proposals one after another. The acceptor A1 receives the prepare request from p1 first and sends back a promise. After that, it receives a prepare request from p2 with a higher number and responds back with a promise again. Then, p1 sends an accept proposal request, which the acceptor rejects. Therefore, p1 sends another proposal (prepare request) with a higher number. The acceptor would send an acceptance for this, rejecting the accept request from p2. This is how the loop continues where p1 and p2 keep sending in new proposal numbers greater than the one before and end up in an infinite loop.
![img2](https://github.com/lkuper/CSE232-2023-09/blob/main/assets/images/Nov27_Note11_Q2image.png)

### Q3

*(Contributed by Brian Mak)*

It seems to me that even after a value has been chosen, a proposer can send another proposal with a higher proposal number and change the chosen value. Is this statement correct?

#### Discussion summary for Q3

No, it’s not correct. Axiom P2  states that any higher-numbered proposer must have the same value. Algorithmically, if a value has been chosen, the proposers will get messages back from the acceptors with that proposal number and its value attached, then the proposer can only send Accept messages with this value. Since a value has already been chosen, acceptors are not able to renegade on a “chosen” value in phase 2.

### Q4 (if time)

In section 3 of the paper, Lamport writes: "Since failure of the leader and election of a new one should be rare events, the effective cost of executing a state machine command—that is, of achieving consensus on the command/value—is the cost of executing only phase 2 of the consensus algorithm."

Why does Lamport say that in this state-machine scenario, we only have to be concerned about the cost of phase 2?

#### Discussion summary for Q4 (if time)

We can actually skip phase 1. This is because phase one does soft leader election, and if there is already a leader, the prepare/promise messages are unnecessary. We can use phase 1 settings and continue with phase 2.


## Errata

Typos or other issues found in the paper:

NA

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

NA

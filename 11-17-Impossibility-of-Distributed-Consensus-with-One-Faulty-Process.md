# Discussion for Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson, "Impossibility of Distributed Consensus with One Faulty Process" (JACM 1985)

## Paper overview

This paper discusses the problem of reaching consensus in an asynchronous network model with a crash fault tolerance model. It details how it is impossible to create a consensus protocol in such a system that satisfies all three properties of agreement, validity, and termination. In fact, if even one processes is faulty in this system, it is impossible to guarantee all three of these properties. This is shown via a proof by contradiction of that a consensus protocol is totally correct (has all three properties), "...in spite of one fault." Its then briefly shown that is still possible to implement a consensus protocol that maintains at least some of the properties.

## Discussion questions

### Q1

In class last time, we talked about the _validity_, _agreement_, and _termination_ properties of consensus protocols.  How do those concepts map onto the definitions that Fischer, Lynch, and Paterson use?  In particular, how would you explain "partially correct" and "totally correct" in terms of these properties?

#### Discussion summary for Q1

Agreement means all processes decide on the same value, validity means that this value will be one of values proposed by some process (not some arbitrary value), and termination means each correct process eventually decides on a value. With regards to the FLP definitions, these properties map to their concept of "partially correct" and "totally correct". Having "partial correctness" means that all processes share the same decision value (agreement), and this value will be either 0 or 1 (validity). This definition can be extended into "total correctness" by adding the condition that every run of the protocol is a deciding run (termination). Although, in the paper they bring up the notion of being "totally correct in spite of one fault", which only considers whether "admissible" runs are deciding runs. (An "admissible" run means only one process can fail, and that nonfaulty processes have guaranteed communication.)

### Q2

*(Contributed by Nathan Liittschwager, a former CSE232 student)*

When reading theoretical papers, it is important to understand where certain assumptions are being used. In their proof of theorem 1, the authors opt for a proof by contradiction, by assuming that there is a totally correct protocol P in spite of a faulty process. Recall a *totally correct* process is necessarily *partially correct*. Where is *partial correctness* used in the proof? (Cite a paragraph, or lemma.)  What is derived from that assumption? Where is the assumption that the a process is *faulty* used? What is derived as a result? If you have extra time, say why these assumptions are important to the overall proof.

#### Discussion summary for Q2

In the proof of Theorem 1 in Fischer, Lynch, and Paterson's paper, the concept of partial correctness is used in the initial stages of the argument. Specifically, the assumption of partial correctness is utilized in the discussion leading to Lemma 2. In the proof of Theorem 1, the assumption of partial correctness leads to the derivation that bivalent initial configurations must exist. This is because if all initial configurations were univalent, it would contradict the protocol's partial correctness. The assumption of a faulty process is used to show that in the presence of such a process, a protocol can't always guarantee a decision in a finite amount of time. This demonstrates the impossibility of a totally correct protocol in asynchronous systems with even one faulty process. These assumptions are key to the proof as they reflect real-world conditions in distributed systems, highlighting the fundamental challenge of achieving consensus in such environments.

### Q3

*(Contributed by Kajal Nitin Patil)*

In the presented proof of the impossibility of consensus in the asynchronous network model, crash fault model is assumed in which process failures cannot be detected. If instead, we assume the fail-stop model (where process failures can be detected), is consensus still not feasible?

#### Discussion summary for Q3

If we were to assume the fail-stop model, it would be fairly simple to reach consensus. For example, if the consensus protocol is running, and a failure is detected, the system could just restart the protocol without including the failed processes. Of course, this would result in a potentially large slowdown, but consensus could certainly still be reached. For this reason, having a fail-stop fault model would essentially be the same as having consensus. The only problem with making this assumption is that it is something incredibly tricky to attain in an asynchronous network model, where fault detection is obscured by the fact messages can take arbitrarily long amounts of time to be received.


### Q4 (if time)

*(Contributed by Shun Kashiwa)*

Despite the impossibility shown in the paper, in the conclusion, the authors claim that it doesn’t mean the consensus problem is unsolvable in practice. One workaround they suggest is to provide a probabilistic guarantee on termination. This is interesting to me because if you can guarantee that each “round” would yield a consensus at some probability, you can repeat the procedure and eventually reach a consensus at a very high probability. What are high-level approaches to providing such probabilistic guarantees?

#### Discussion summary for Q4 (if time)

Probabilistic Timeouts: Instead of having a strict, fixed timeout, you introduce a level of probability into the waiting process. By introducing this probabilistic element, you make the system more tolerant to occasional delays, reducing the chances of false suspicions.

## Errata

Typos or other issues found in the paper:

N/A

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

N/A

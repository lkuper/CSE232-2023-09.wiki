# Discussion for Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson, "Impossibility of Distributed Consensus with One Faulty Process" (JACM 1985)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

In class last time, we talked about the _validity_, _agreement_, and _termination_ properties of consensus protocols.  How do those concepts map onto the definitions that Fischer, Lynch, and Paterson use?  In particular, how would you explain "partially correct" and "totally correct" in terms of these properties?

#### Discussion summary for Q1

[TODO for scribes]

### Q2

*(Contributed by Nathan Liittschwager, a former CSE232 student)*

When reading theoretical papers, it is important to understand where certain assumptions are being used. In their proof of theorem 1, the authors opt for a proof by contradiction, by assuming that there is a totally correct protocol P in spite of a faulty process. Recall a *totally correct* process is necessarily *partially correct*. Where is *partial correctness* used in the proof? (Cite a paragraph, or lemma.)  What is derived from that assumption? Where is the assumption that the a process is *faulty* used? What is derived as a result? If you have extra time, say why these assumptions are important to the overall proof.

#### Discussion summary for Q2

[TODO for scribes]

### Q3

*(Contributed by Kajal Nitin Patil)*

In the presented proof of the impossibility of consensus in the asynchronous network model, crash fault model is assumed in which process failures cannot be detected. If instead, we assume the fail-stop model (where process failures can be detected), is consensus still not feasible?

#### Discussion summary for Q3

[TODO for scribes]


### Q4 (if time)

*(Contributed by Shun Kashiwa)*

Despite the impossibility shown in the paper, in the conclusion, the authors claim that it doesn’t mean the consensus problem is unsolvable in practice. One workaround they suggest is to provide a probabilistic guarantee on termination. This is interesting to me because if you can guarantee that each “round” would yield a consensus at some probability, you can repeat the procedure and eventually reach a consensus at a very high probability. What are high-level approaches to providing such probabilistic guarantees?

#### Discussion summary for Q4 (if time)

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

# Discussion for: Seth Gilbert and Nancy A. Lynch, "Perspectives on the CAP Theorem" (IEEE Computer, 2012)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

*Contributed by Zeyu Wang*

In the "Proving CAP" section of page 2, it is clear to me that message loss during communication could p2 unable to determine whether to return response v1 or v2. What I do not understand is that how is that a trade-off between safety and liveness? In other words, is there a way to avoid this safety issue by sacrificing liveness? Or vice versa? Because this really seems only a communication issue here, nothing related to liveness.

#### Discussion summary for Q1

Suppose we have two processes, namely P1 and P2. Assume that both the processes belong to different partitions, and each process holds the value of a variable x. However, suppose the value of x with P1 is 5 and with P2 is 6. Since the two processes belong to different partitions, they cannot communicate with each other. So, when a client requests for the value of x to P1, it has two options:
1. Either respond to the client's request with the value of x it has, which in this case is 5. Here, we ensure availability by promptly responding to the user's request, at the cost being consistent.

2. The other option is to wait for the partition to resolve, in which case both the processes will be able to agree to a consistent value of x and then respond. Doing so ensures consistency, at the cost of being unavailable to attend to the client's request.

Since availability and consistency are canonical examples of liveness and safety properties respectively, we can conclude that there is an evident tradeoffs between the two properties. As the CAP conjecture states, as long as systems are prone to network partitions, consistency and availability will always be in tension, making it inherently difficult to achieve with simultaneously.

### Q2

Two related questions about partition tolerance:

*Contributed by Yunqian Cheng*

The discussions around CAP in this paper have been surrounding consistancy and availability, however, why is there little discussion about partition tolerance? Is it considered a default that partition will always, eventually happen for a system with parts that communicate with one another with messages? What would a partition tolerant system look like?

*Contributed by Michael Soebroto*

In the CAP theorem, what is the importance of mentioning “Partition tolerance” as one of the parts of CAP when the main concern is primarily the balance of consistency and availability for the dedicated system? Can it be sacrificed to improve consistency and availability?

#### Discussion summary for Q2

[TODO for scribes]

### Q3

*Contributed by Jacob Sanders*

In this paper, it states that "In the case of consensus, safety and liveness are impossible if the system is even potentially slightly faulty." Consider a real-world application where sacrificing safety (like consistency) for liveness (like availability), or vice versa, would be justifiable. When would this trade-off be extremely risky?

#### Discussion summary for Q3

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

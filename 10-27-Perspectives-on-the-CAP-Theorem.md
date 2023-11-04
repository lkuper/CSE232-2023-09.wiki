# Discussion for: Seth Gilbert and Nancy A. Lynch, "Perspectives on the CAP Theorem" (IEEE Computer, 2012)

## Paper overview

This paper takes another look at the CAP Theorem, and recontextualizes it as a specific instance of the more general safety-liveliness tradeoff. The paper then goes on to discuss other theoretical and practical examples of the safety-liveliness tradeoff. The authors survey theoretical works that examine the problem of consensus and the different gradations of safety-liveliness tradeoffs that can be applied to that problem. They also survey of practical solutions to the safety-liveliness tradeoffs, describing methods like Best Effort Availability, Best Effort Consistency, and partitioning a system to subcomponents with different consistency/availability needs.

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

*Response to Yunqian Cheng's question*

In a realistic distributed system there will always be a possibility of partition faults. A completely partition tolerant system is not possible. Therefore, a distributed system will always have a possibility of unreliability. A completely partition tolerant would have no failure ever. 
One could try to mitigate partitions by having backup channels between processes, but a partition would still be possible in the case that all backup channels fail.
An alternate way to go about the issue is to assume that partition is inherent to any distributed system and manually induce or design partitions intelligently in order to ensure liveliness and safety. In the case of AWS, they have many ways of surviving network partitions. If one availability center goes down, they can still communicate with each other. This illustrates that a partition-tolerant system is designed to maintain some level of operability despite partitions. If you build a system to be fault tolerant, but you can’t make it certain to never have partition failure. 

*Response to Michael Soebroto's question*

Consistency and Availability only arise because there might be partitions. If there is a local system, it will always be consistent and available but then won’t be a distributed system. So you will be sacrificing the system. 
Another way one might “sacrifice” partition tolerance is by assuming that the system is distributed but will never have a partition. In this case, the complexity of dealing with partitions is passed off to a lower level of abstraction. In practice this should not be done because it is impossible to build a distributed system that is completely void of partitions.


### Q3

*Contributed by Jacob Sanders*

In this paper, it states that "In the case of consensus, safety and liveness are impossible if the system is even potentially slightly faulty." Consider a real-world application where sacrificing safety (like consistency) for liveness (like availability), or vice versa, would be justifiable. When would this trade-off be extremely risky?

#### Discussion summary for Q3

Consistency (Yes) - Liveness (No)
Amazon - You would want users to have the consistent data if they will be buying an item, if the item is already purchased user should know that so that the same item is not bough twice. I also want my shopping cart to be exactly as I expect, and I’m willing to sacrifice availability. I don’t want to see an item I paid for missing. 

Consistency (No) - Liveness (Yes)
Social Media - I would want people to have access to my social media, but if the content is slightly out of date, it’s not a huge issue. If the number of “likes” varies, that’s okay compared to people not being able to see/access your post. 

Consistency (Yes) - Liveness (Yes) - Risky
Banking - Data is really sensitive, and important so you want consistency and availability. Also, if an individual is withdrawing money it is imperative that the account reflect correct amount. 
High Speed Trading/ Stock markets - Data is again really sensitive


## Errata

Typos or other issues found in the paper:

N/A

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

N/A

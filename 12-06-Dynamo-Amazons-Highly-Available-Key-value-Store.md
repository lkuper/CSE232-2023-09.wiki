# Discussion for: Giuseppe DeCandia et al., "Dynamo: Amazon’s Highly Available Key-value Store" (SOSP 2007)

## Paper overview

This paper looks at Dynamo, which is a distributed data storage solution developed by Amazon and specific to Amazon's internal services. It is designed to handle the vast amount of read and write operations across Amazons global footprint, and is flexible to support the various types of services available. Dynamo is called highly reliable and accessible, even when their are network and/or device failures. Dynamo distributes data across a network of nodes, and are replicated across multiple nodes for fault tolerance. There are many mechanisms within Dynamo like consistent hashing and its conflict resolution mechanism, where data version conflicts are resolved using vector clocks to track updates. If conflicts still occur, then it uses Last Write Wins (LWW) at the data store level, which is primarily for a developer's ease of use due to its simplicity. It also has quorum consistency, where read and write operations are configurable by a certain number of nodes. Further still, Dynamo uses Merkle trees for checking data integrity instead of sending the entire state across a network and can check hashes of leaf nodes or their parent nodes. All these mechanisms are what make Dynamo so useful for data storage. The paper goes over these topics, though in its analysis, it leaves out some details, like their actual performance with real numbers, specific to Amazon.


## Discussion questions

### Q1

The Dynamo paper emphasizes *configurability* as one of Dynamo's design goals, because different applications that use Dynamo have different needs.  With your group, come up with examples of the application-specific configuration choices that a service using Dynamo can make.  What are the tradeoffs involved in those choices?

#### Discussion summary for Q1

The main configuration is discussed in Section 4.5. The quorum system for reading and writing. If you have a higher value of R and Ws... Example application: setting the W to number of nodes and R to one, this is an example of primary back-up. For when you really need safety? Checking out, and the payment has to go through. The two main parameters are R (read quorum) and W (write quorum). If W is set equal to N (the total number of nodes), then the system needs to write to all nodes, which implies no tolerance for failure and ensures strong consistency. On the other hand, if the system is mostly read-oriented with fewer writes, setting a lower W value (like W=1) enhances availability but may lead to inconsistency in read results due to different versions of data being present. Dynamo recommends a configuration of R=2 and W=2 in a system with N=3 nodes. R+W>N, in this case, 4>3, ensures that a read operation following a write operation retrieves the most recent write, thereby maintaining read your write consistency. This configuration choice between prioritizing reads or writes depends on the application's requirements. For instance, in the shopping cart scenario, prioritizing write operations (ensuring writes are successful) is crucial for a good user experience, and it’s more important to have writes because you want to prioritize consistency. Set R to 1 and W to the number of replicas for storing all the products and for showing all the products on promotion. For shopping cart, combine versions. “Last write wins” for making sure that when a customer starts to use the site and how long they use the site for is correct. A product is included two times instead of not at all in a shopping cart. Many versions of tracking a package where the most latest version is picked.

### Q2

(Inspired by a question suggested by Albert Lee)

The paper is quite emphatic about the number 99.9.  For example, Section 2.2 of the paper says, "at Amazon, SLAs are expressed and measured at the 99.9th percentile of the distribution".  What is an SLA?  What "distribution" are the authors referring to, and why do we care about the 99.9th percentile specifically?  What would be some alternative ways to express and measure an SLA, and what's wrong with those alternatives (according to the Dynamo authors)?

#### Discussion summary for Q2

SLA: service-level agreement, think of it in terms of IT–if you’re providing IT services for customers, and something goes out, your SLA says, 'We’ll have your system back on in x amount of time.' A promise from the service to the client, or also from the client to service? With 99.9% of the time, 0.1% of the time, you can have a failure with the SLA. Distribution of the 99.9 percentile is … is it a global distribution, generally, etc.? We assume they’re talking about a global-wide distribution. Any operation which they’re to solve with this particular method, 99.9% it’s successful. 0.1% of the time you may try to load your shopping cart very slowly. Alternatives: you could say there’s a failure probability that is negligible in a polynomial. They are expressing it in terms of success probability, versus failure probability. In customer service, it’s better to focus on your success rate, not your failure rate. An SLA is a feature that Dynamo provides that the person using Dynamo particularly wants. 99.9th percentile is the best because its the edge cases where something unexpected happens which allows them to test and take care of those edge cases. Some alternative ways are 'average, mean, and expected variance' which doesn’t work as well as the 99.9th percentile. The average typically will work well but using the 99.9th percentile is better for catching the worst scenarios of requests. 99.9 because the 100th will probably be errors that can’t be fixed at all so 99.9 is better.

### Q3

During lecture on Monday, we discussed representing the contents of a shopping cart as a set, and using the set union operation to merge different versions of a shopping cart.  This example is discussed in section 2 of the Dynamo paper:

> For instance, the application that maintains customer shopping carts can choose to “merge” the conflicting versions and return a single unified shopping cart.

Why does this merge need to be handled at the application level instead of at the data store level, i.e., in Dynamo itself?  If an application does *not* provide its own merge mechanism, what does Dynamo do in that case?  What are the pros and cons of handling merges at the application level, versus handling merges at the data-store level?

#### Discussion summary for Q3

At the Dynamo level, by default it’s using vector clocks. For all the business level intelligence, it doesn’t have the business context of why they’re retrieving that data. From a user-perspective, as long as you 'see' a unified shopping cart, you need liveness versus safety. The reason they’re making these decisions is so that you can have write availability all of the time. If you have to wait for a centralized update, that can create a problem. Example of git conflict. The design is for the application the merges. Since it was using vector clocks, Dynamo would give priority to the vector clocks? By default, it’s sending both the versions to the application. Application-by-application basis. The benefits are that the application-base has context, better for system implementation and efficiency. If it’s done at the Dynamo level, you don’t have to have conflict resolution. If the application doesn’t handle the merge mechanism, Dynamo relies on two default strategies: vector clocks or the Last Writer Wins (LWW) policy at the data store level. Handling merges at the application level allows processing to be done at the edge of the network, but the disadvantage is that we must trust the client. This is relevant in Dynamo's use case, as it is used internally within Amazon's services, so trust is assumed for all the nodes. The advantage of merging at the data store level is the simplicity of implementation, as LWW is a straightforward, default approach. Yet, this might not always be suitable for all types of data and could result in potential data loss or oversimplification in conflict resolution. Merge is not allowed in 'data store' because it is too hard to do in a 'data store' when looking at 'simple policies'. There can also be problems with availability in 'data stores' making it more difficult to do merges. If there is no merge in the application, then the 'data store' will just be able to do a 'simple policy' like 'last write wins'.

### Q4 (if time)

Earlier in the course, we discussed vector clocks, and one of the use cases we saw was Birman et al.'s CBCAST causal broadcast protocol, which uses vector clocks to ensure that message delivery order respects the causal order.  It would be possible to build on top of the CBCAST protocol in a straightforward way to implement a key-value store that provides causal consistency.

If you did this, would the resulting data store *also* ensure eventual consistency, as Dynamo does?  Why or why not?  Discuss with your group.

### Discussion summary for Q4 (if time)

Dynamo by default doesn’t ensure total or causal order. If you add A, then B, then C, they will be added in the correct order. The other group concluded that there is no way of knowing whether things are in the right order in the end. So there's differing opinions
Additionally, not all groups discussed this question.

## Errata

Typos or other issues found in the paper:

N/A

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

N/A

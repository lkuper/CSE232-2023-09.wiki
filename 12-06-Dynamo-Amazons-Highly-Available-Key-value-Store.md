# Discussion for: Giuseppe DeCandia et al., "Dynamo: Amazon’s Highly Available Key-value Store" (SOSP 2007)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

The Dynamo paper emphasizes *configurability* as one of Dynamo's design goals, because different applications that use Dynamo have different needs.  With your group, come up with examples of the application-specific configuration choices that a service using Dynamo can make.  What are the tradeoffs involved in those choices?

#### Discussion summary for Q1

[TODO for scribes]

### Q2

(Inspired by a question suggested by Albert Lee)

The paper is quite emphatic about the number 99.9.  For example, Section 2.2 of the paper says, "at Amazon, SLAs are expressed and measured at the 99.9th percentile of the distribution".  What is an SLA?  What "distribution" are the authors referring to, and why do we care about the 99.9th percentile specifically?  What would be some alternative ways to express and measure an SLA, and what's wrong with those alternatives (according to the Dynamo authors)?

#### Discussion summary for Q2

[TODO for scribes]

### Q3

During lecture on Monday, we discussed representing the contents of a shopping cart as a set, and using the set union operation to merge different versions of a shopping cart.  This example is discussed in section 2 of the Dynamo paper:

> For instance, the application that maintains customer shopping carts can choose to “merge” the conflicting versions and return a single unified shopping cart.

Why does this merge need to be handled at the application level instead of at the data store level, i.e., in Dynamo itself?  If an application does *not* provide its own merge mechanism, what does Dynamo do in that case?  What are the pros and cons of handling merges at the application level, versus handling merges at the data-store level?

#### Discussion summary for Q3

[TODO for scribes]

### Q4 (if time)

Earlier in the course, we discussed vector clocks, and one of the use cases we saw was Birman et al.'s CBCAST causal broadcast protocol, which uses vector clocks to ensure that message delivery order respects the causal order.  It would be possible to build on top of the CBCAST protocol in a straightforward way to implement a key-value store that provides causal consistency.

If you did this, would the resulting data store *also* ensure eventual consistency, as Dynamo does?  Why or why not?  Discuss with your group.

### Discussion summary for Q4 (if time)

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

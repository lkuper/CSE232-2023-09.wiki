# Discussion for Felix C. Gärtner, "Fundamentals of Fault-Tolerant Distributed Computing in Asynchronous Environments" (ACM _Computing Surveys_, 1999)

## Paper overview

The paper defines a fault-tolerant system as one that can take a series of actions to recover from an invalid state into a valid one. It classifies the different kinds of fault handling as masking (keeps the system safe and live in the event of a fault), non-masking (keeps the system live in the event of a fault), and fail-safe (safely stops in the event of a fault). It identifies redundancy in at least one of space (has a valid state that is impossible without faults) or time (has actions that will never be run without faults) as key to fault tolerance, and discusses some of the real-world implementations of these redundancies. It highlights difficulties in fault detection in asynchronous networks and suggests that recognizing these limitations is crucial for building reliable systems.

## Discussion questions

### Q1

*(Contributed by Seeum Faruque)*

The paper says that non-masking fault tolerance is used in cases where masking is too expensive or impossible to implement for the system. Can you think of any examples of such a case?

#### Discussion summary for Q1

- ChatGPT will return a response within a certain amount of time, even if that response is incorrect.
- Web caches do something similar, only responding with what they have and relying on eventual correctness.
- Cloud computing platforms in general will prefer processing whatever data they can to freezing in the event of a fault.
- Digital TV is somewhat like this in the event of a poor signal. The output may contain visual errors, but the stream will continue as long as not too much data is corrupted.

### Q2

Section 7.4 of the paper discusses the notion of a *failure detector* that can determine whether a process has crashed.  Failure detectors have been extensively studied in distributed computing.  A "perfect" failure detector is one that correctly identifies every crashed process as having crashed, and does not incorrectly identify any non-crashed process as having crashed.

It can be shown that perfect failure detection is impossible to implement in an asynchronous distributed system.  Intuitively, why do you think this might be the case?

If we can't have perfect failure detection, what are some reasonable alternatives that are actually implementable and that work "well enough" in practice?

#### Discussion summary for Q2

In asynchronous systems, it is not possible to determine why a node is not responding to a message. It could be that messages keep getting lost, or the node may be overwhelmed or paused for garbage collection. We need reliable delivery in finite time to truly determine if a node is online or not, which is simply infeasible in the real world.

However, if a node fails to respond to multiple pings, or it fails to send heartbeat/watchdog messages to some controller for too long, there is a high probability that it has experienced a fault so severe that we may as well declare it down, even if it is technically still running. If it can't even respond to a ping then it will likely experience difficulties sending and receiving messages with actual content. In order to ensure that the failure detection system operates with low overhead, it may be desired to send ping/heartbeat messages outside of any network enhancement systems (such as CBCAST and FIFO) that may be in use. Care must be taken to ensure that the system does not violate safety protocol when doing so.

### Q3

Section 7.2 of the paper discusses how it can be difficult to determine whether a global predicate holds in a distributed system. Gärtner writes, "In fact, settings can easily be constructed in which two nodes observe the same computation but arrive at different decisions on whether a global predicate held or not."  Can you come up with such an example?  (If your group has trouble constructing an example on your own, you could try looking at the two papers Gärtner cites to support this point.)

#### Discussion summary for Q3

Due to message delay, nodes may witness the results of a shared computation at different times. For instance, when taking a global snapshot, events that happened after the snapshot was initiated may or may not be included in the snapshot depending on how long it takes messages to be delivered. For another example, any node involved in a deadlock could end up being the first one to conclude that there is a deadlock due to delays in querying who is trying to lock what.

We could also consider cases where we have distributed knowledge of a fact that changes the meaning of a computation, but not global knowledge of that fact. This overlaps with the previous cause, as often in these cases the fact is being transmitted between nodes but not all messages have been delivered yet.

## Errata

Typos or other issues found in the paper:

None noted.

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

Several people complained that the example of a fault given was not specific to distributed systems. The paper made it seem like it was going to go a bit more into specifics about the kinds of distributed faults and some ways to handle each one, but the example given was memory corruption.

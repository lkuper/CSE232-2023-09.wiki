# Discussion for Felix C. Gärtner, "Fundamentals of Fault-Tolerant Distributed Computing in Asynchronous Environments" (ACM _Computing Surveys_, 1999)

## Paper overview

[TODO for scribes]

## Discussion questions

### Q1

*(Contributed by Seeum Faruque)*

The paper says that non-masking fault tolerance is used in cases where masking is too expensive or impossible to implement for the system. Can you think of any examples of such a case?

#### Discussion summary for Q1

[TODO for scribes]

### Q2

Section 7.4 of the paper discusses the notion of a *failure detector* that can determine whether a process has crashed.  Failure detectors have been extensively studied in distributed computing.  A "perfect" failure detector is one that correctly identifies every crashed process as having crashed, and does not incorrectly identify any non-crashed process as having crashed.

It can be shown that perfect failure detection is impossible to implement in an asynchronous distributed system.  Intuitively, why do you think this might be the case?

If we can't have perfect failure detection, what are some reasonable alternatives that are actually implementable and that work "well enough" in practice?

#### Discussion summary for Q2

[TODO for scribes]

### Q3

Section 7.2 of the paper discusses how it can be difficult to determine whether a global predicate holds in a distributed system. Gärtner writes, "In fact, settings can easily be constructed in which two nodes observe the same computation but arrive at different decisions on whether a global predicate held or not."  Can you come up with such an example?  (If your group has trouble constructing an example on your own, you could try looking at the two papers Gärtner cites to support this point.)

#### Discussion summary for Q3

[TODO for scribes]

## Errata

Typos or other issues found in the paper:

[TODO for scribes]

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

[TODO for scribes]

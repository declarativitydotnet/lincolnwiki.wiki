<!-- Name: RobustElastic -->
<!-- Version: 7 -->
<!-- Last-Modified: 2009/07/24 19:10:06 -->
<!-- Author: jmh -->

## Robust Elastic Software: A Robust Statistics Perspective

I'm thinking aloud below, and this is not crisp yet.  But I think there's a line of attack here for systematically addressing the programming and provisioning of robust elastic systems for the cloud.  Possibly something that could even be automated, or semi-automated, in a declarative context.

*Background:*
 - Observation (thanks to Neil Conway):  Well behaved distributed protocols like Paxos can be modeled by [robust statistics](http://en.wikipedia.org/wiki/Robust_statistics) (aggregation functions) over the population of nodes.  E.g. Paxos decisions are reached in the something like the Median time for a participant to respond.  
	- By contrast, fragile distributed protocols like 2PC are modeled by non-robust statistics, e.g. MAX time to respond.
	- As anyone who's been a TA knows, Median is a nice robust statistic, not perturbed by small numbers of outliers, whereas AVG or MAX can be jerked around by a single outlier.  (For more on robust stats, there's an intro in [my data cleaning survey](http://db.cs.berkeley.edu/jmh/papers/cleaning-unece.pdf).  But the simple way to think about it is "how many values does an adversary or bad luck need to perturb before they can make the statistic go wild?") 

 - Idea 1 (analytic): in writing an optimizer for Lincoln, we will want to capture these kinds of performance statistics.  If we succeed, we will have a scheme to identify "robustness bottlenecks" in  program performance!
 - Idea 2 (constructive): Once we find these non-robust behaviors, can we shift them to behaviors that have robust cost statistics?  Arguably this is the end goal of High Availability, but maybe by seeing it through the lens of cost estimation we can innovate here (I think so!)

 - Research Questions: How do we achieve these two ideas?  What is hte cost of robustifying code?  At what scale should we invest in such robustification?  This latter is especially important in an "elastic" setting, where the scale of the system may change over time and hence the use of robustness mechanisms might need to adjust or change as the system expands and contracts.


*Robustifying Distributed Code:*

Let's look at some existing examples of robustification, see what they bring to mind:
	- Robustifying components via replicas:  2PC is sensitive to a single failure/delay.  A natural trick is to replace each component in a 2PC protocol with a Paxos group of 2k+1 replicas.  Then 2PC's expected performance is modeled by MAX(MEDIAN(latency)) across the groups.  This has what the robust stats folks call a [breakdown point](http://en.wikipedia.org/wiki/Robust_statistics#Breakdown_point) at k+1: you can have k simultaneous failures or outlying delays and still operate within the "standard" performance regime.  (The value of the MAX(MEDIAN) with k faults or less can probably be nailed down at something modest .. perhaps the way to talk about it is the Mean Time To Outlier).  (Another way to model this is as the "k-[trimmed MAX](http://en.wikipedia.org/wiki/Trimmed_estimator)")
	- MapReduce stragglers: The idea with Google's MapReduce straggler scheme (which, BTW, is reminiscent of to [Antoshenkov's competition scheme in DEC RDB](http://portal.acm.org/citation.cfm?id=765852)) is to turn MAX(latency) into something more like AVERAGE(latency) by scheduling redundant idempotent tasks on random machines (after a delay).  In essence it takes multiple samples from the performance distribution to get closer to average via the central limit theorem.
           - Sidenote: Neil brought up the point that some [http://en.wikipedia.org/wiki/Group_communication_system Group Communication Systems] protocols require a stable majority -- the same N/2+k nodes have to agree on each round -- whereas Paxos just requires an arbitrary majority each time.  This is good because there are more than ''n choose (n/2 + 1)'' such majorities.  Note this is a different argument from the sampling/CLT argument above, so a somewhat different angle on robustification.
	- Duplicate insensitive aggregates: In the [TAG work on distributed aggregation](http://portal.acm.org/citation.cfm?id=844142), we pointed out that for "duplicate insensitive" aggregates like MIN, you could play games like eagerly retransmitting snooped messages -- essentially converting MAX(latency) across paths in an aggregation tree into something more like MIN(latency) in a better-connected DAG.  This is not unlike the Google MapReduce trick -- it relies on idempotent accumulators in the agg.
	- Approximating dup-sensitive aggs with dup-insensitive ones: [Nath and Gibbons](http://portal.acm.org/citation.cfm?id=1031525) subsequently observed that some order- and duplicate-*sensitive* aggs like COUNT can be approximated by order- and duplicate-*insensitive* techniques using sketches, extending the TAG trick quite a lot.  That's an example that coerces robust behavior out of a task by modifying the declarative specification slightly (in this case by tolerating approximation error.)  There are other extensions of this trick (see [Minos' most recent tutorial](http://www.softnet.tuc.gr/~minos/Talks/vldbSchool08-2up.pdf,),  slides 103-113).

*Moving forward:*
 - Perhaps we can think about distributed system design this way...
	1. Capture robust statistics of underlying system parameters like message latency (e.g. median, and a robust analog to variance like [Median Absolute Deviation (MAD)](http://en.wikipedia.org/wiki/Median_absolute_deviation)).
	2. Ask what can be achieved within the expectations of this robust performance regime.  This tells you what the system *should* be able to do if well designed.
	3. Identify robustness bottlenecks -- the performance equivalents of "single points of failure" and the like.  Note that these need not be single, really .... for example, anything that depends on an average of nodes at any point is not robust despite the apparent "smoothing" of average.
	4. Think about how to design or even compile robustness in -- we have a bunch of examples above of ways to do this, we should try to taxonomize these approaches into some design process.
        5. Capture the resource utilization and latency costs of these robustification schemes.

 - There are undoubtedly connections here with traditional HA research like process pairs and RAID, including the importance of not only MTTF but also MTTR.  Also there is all the [Santa Fe Institute style stuff](http://www.santafe.edu/research/topics-information-processing-computation.php) on highly redundant systems in nature and the like. But the viewpoint I'm thinking of is obviously intended to be more achievable, and has some nice properties for our general agenda...

	A. Perhaps we can automate the use of tricks from our taxonomy (4) above via rewriting tricks.  This would be a really nice story for elasticity in the cloud -- the rewriting is done when robustifying the estimators has useful cost/benefit properties.
	B. Maybe by thinking in these terms, we will see a wider variety of tricks in the taxonomy.  The TAG/Nath thing intrigues me a lot in this context...
	C. Can we analyze declarative programs to identify robustness bottlenecks?  An exemplar to get us started here is to think about how we'd discover via static analysis that MEDIAN is the right metric for a majority vote specification: i.e. we have (in SQL terms) a COUNT agg checked only by a HAVING clause threshholded at MAX/2...

*Todos:*
 - idempotency in overlog.  clearly deduction is idempotent, but to ensure that across machines is hard (requires replication a la paxos yes?)
 - monotonicity checks in overlog, a la Ross.  Critical.
 - how does gossip fit in the taxonomy??  other redundant comm schemes that aren't idempotent (loopy BP and other convergent computations?  convex opt, submodular opt?)

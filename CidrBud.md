<!-- Name: CidrBud -->
<!-- Version: 21 -->
<!-- Last-Modified: 2010/09/26 07:53:58 -->
<!-- Author: palvaro -->

# code and analysis, bottom-up

== Mini-protocols == 

CidrBudProto

## Storage

CidrBudStorage

## Carts

### Disorderly Cart

https://trac.declarativity.net/browser/bud/test/cidr/cart.rb
[[Image(BasicCartServer_gvoutput.pdf, 350px)]]

Note -- due to some bug, the cluster (checkout_guard, checkout, j) is getting hoisted into stratum 2 for no good reason.  still working on this...  it should look like two nice, clean clusters.

Points:

 1. The client (owning client_action) and server are in the same stratum (we called them "monontonic components" in the POPL draft).
 2. The replication of cart_action does not cross any stratum boundaries
 3. (1) and (2) mean that the order in which replicas receive action tuples from a client or another replica does not affect the result.
 4. We have a point of order when we get a checkout request and need to 'seal' the aggregate.  We need to add some coordination here (not yet done).  

### ImperativeCart

https://trac.declarativity.net/browser/bud/test/cidr/imperative_cart_kvs.rb
[[Image(ImperativeCartServer_gvoutput.pdf, 350px)]]

Points:

 1. The client and server are not in the same stratum.
 2. Replication of the KVS crosses a NEG/+ cycle.  
 3. (1) and (2) mean that the order in which replicates receive updates from clients or from other replicas may affect the results.
 4. Every update to the shopping cart  from a client is a point of order.
 5. Every replication of an update to another replica is a point of order.
 6. (4) and (5) compose into a (conservative) coordination protocol: block the client till all server replicas are updated.  This is the composition of the client waiting for an ack from the server and the server waiting for acks from each other server (see the delivery protocols and their use in the storage system on the links above).


# Discussion

## Stratification

https://trac.declarativity.net/browser/bud/lib/bud/strat.rb

To review, we carry out an ordinary stratification of the global bud program (client and server code, instantiated classes, superclasses etc).  Each predicate is assigned to a stratum in the following way:
 1. All predicates are initially assigned to stratum 0.
 2. The parser gives us a depends relation defined as depends(Head, Body, Negated, Temporal, Async) where Temporal is true if the rule is of a temporal type (<+ or <-) and Negated is true if Body is a negated subgoal in the a rule with head Head, or if B is a subgoal in which one or more of the arguments in Head is aggregated.  Async is true if the type of Head is 'channel'.
 3. The transitive closure of the depends relation is computed, greedily propagating the value of Negated and Temporal.
 4. If the transitive closure shows a cycle with a temporal edge, we call it a 'temporal cycle'.
 5. Given a predicate P appearing in the head of an async rule, we call all predicates Q reachable from P in the transitive closure 'async-derived' and the path from P to Q an 'async-derived path'.  If at least one predicate in all async-derived paths from P is persisted, we call the P 'guarded' (um, help?)
 6. If the closure shows a cycle with negation and no temporal edge, the program is unstratifiable.  
 7. Otherwise, predicates are assigned to strata according to the following rules.  Given a direct dependency between Head and Body,
  1. Head is in a higher stratum than body if it is NOT a part of a temporal cycle AND 
    1. It is negated, deleted or aggregated, or
    2. The rule is an async rule, and Head is not guarded.
  2. Head is in at least as high a stratum as body otherwise.

## Meaning

The intuition behind this analysis is that sets are innately 'eventually consistent' data structures as long as they can be continually defined constructively (via monotonic logic).  I can do pipelined semi-naive all I want, because networks only delay and scramble messages, and my global fixpoint doesn't care when or in what order they arrive.  The important exceptions to this are:

 1. Unguarded asynchrony.  Even (at a glance) purely monotonic programs can run into issues with this if events are allowed (events are after all a shortcut that makes programmers not need to actually delete the event at the end of each timestep).  Consider R join S where both R and S originate on the wire.  Only if both are persisted is this join monotonic: if one or the other is an event R and S tuples may not commute freely (pipelined hash join, etc).
 2. Negation and aggregation.  This should not surprise us: both entail 'universal quantification' over a set that is still 'becoming.'  Do we wait or do we do something hasty?  In Bud/Dedalus, negation comes in two flavors:
  1. Finite.  Nice clean stratum boundaries on the visualizations
  2. Infinite.  Cycles through negation are allowed if they spend time (and thus locally stratify on time.  But each time around them, we commit a potentially order-sensitive result to downstream predicates).
 3. Deletion.  Negation (or aggregation) hidden by the runtime.


## Points of Order.  Order

Every place that one of these exceptions occurs (every edge that crosses a dotted box, and every edge in a cycle that has to cross both a (+) and a NEG to get around the cycle) is a point of order.  For the purposes of our examples, the easiest imaginable coordination protocol to ensure order preservation is synchronization: wait for acknowledgement before doing the next thing.  As I argue above, if the client waits for an ack, and the server, before acking, waits for acks from each replica, we have 2PC/"eager replication".  It is easy to discover the hierarchy Best Effort -> Reliable Delivery -> Quorum Delivery -> Replicated KVS, as the examples show.  And it should be easy to make it run slowly on EC2!

## The Viz

Clearly the visualization needs work.  It probably makes sense to collapse:
 1. cycles with negation/aggregation/deletion AND a temporal operator.  
 2. such nodes, or pairs of strata "handled" by a coordination annotation.

into individual nodes, perhaps specially colored.

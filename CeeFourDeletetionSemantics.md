<!-- Name: CeeFourDeletetionSemantics -->
<!-- Version: 6 -->
<!-- Last-Modified: 2010/01/26 11:27:25 -->
<!-- Author: wrm -->
# Proposed Deletion Semantics / Algorithm for c4

Consider a timestepped execution model similar to the model underlying Overlog and Dedalus.  A timestep corresponds to the batch processing of a set of input events, which queue up between timesteps.  Within a timestep, programs are stratified wrt to negation and aggregation (we will relax this later), and hence correspond to a series of equivalence classes or strata with a topological ordering.

## Terminology

"Removal" --  A removal is a ground tuple corresponding to an external deletion event (message, host call).  As such, removals are ALWAYS presented at stratum 0.

"Anti-derivation" -- An antiderivation is a ground delta tuple annotated as negative (-).  Antiderivations are outside of the formal semantics, and always refer to IDB predicates.

"deletion" -- this refers to the low-level operation of removing a tuple from the store.

## Basic (nonmaterialized) semantics

No IDB is materialized.  Hence, at each timestep the IDB is regenerated with reference to the EDB.  Because the program is stratified, it is easy to see that and IDB tuples in a previous timestep that depended (transitively, exclusively) on an EDB tuple that was removed prior to this timestep will not be re-derived.  Conversely, tuples that depended on the absence of a tuple that previously did not exist but now does will likewise not be rederived.

## Materialized semantics

Here, we store IDB facts across timesteps, like materialized views in SQL.  We'll use a variant of the DRed algorithm.

### Algorithm

Evaluation of each stratum begins with a set I of (+) tuples and a set D of (-) tuples.

#### Step 1: Delete

Create a set N of antiderivations by initializing it to the set D.  Repeat until fixpoint(N): 
    1. evaluate each rule strand with the deltas in N.
    2. add any deduced tuples to N.

For each tuple in (N - D), the set of predicates "owned" by this component, delete it from its relation using the low-level table delete procedure.  Not that before we do this, each element of (N - D) corresponds both to a low-level deletion and to an anti-derivation.  Now it corresponds only to an anti-derivation, and is hence possible input to higher strata.

#### Step 2: Rederive

This is the basic semi-naive algorithm starting with initializing the set P from the set I, and computing to fixpoint(P).

The input to the next stratum is N and P (in fact, all we need is the projection of (1-step) dependencies in the next stratum to predicates in N and P, but this is an optimization).  Evaluation proceeds there identically.


All the proofs we want are likely to rest on the intuition that predicates can only depend in a way that changes "polarity" on predicates in lower strata, and that the number of strata and predicates are both finite (if the program is stratifiable).

### Proofs

#### Lemma 1 : Non-Materialized (I1) \subset Stratified-DRed (I2)
 * Let i be the first timestep where I1 and I2 differ.  In particular, I1 == I2 at i-1.  Assume we are in timestep i.

 * Let stratum s be the first stratum where I1 and I2 differ.  Consider tuple t in I1 but not in I2.

 * *Case 1:* t is not in either I1 and I2 in timestep i-1.  Intuitively, this is the case where "Stratified-DRed" fails to derive a *new* tuple it should.  (This case is obvious.)  In this case, t must be entailed by a tuple in I@i (the set of tuples added to the database in timestep i).  All tuples entailed by I@i are in I2@i by definition of how I2@i is computed.  Contradiction in case 1.

 * *Case 2:* t is in both I1 and I2 in timestep i-1, and t is not entailed by any tuples in I, or any anti-tuples in D.  Intuitively, this is the case where "Stratified-DRed" incorrectly deletes an *existing* tuple t, by deriving its anti-tuple t'.
    * Clearly, pred(t) is in stratum s -- if pred(t) were below stratum s, then there would be some lower stratum, r, than s that is inconsistent (because t' would be derived at r), and if pred(t) were at some stratum r', above stratum s, then t' would not be derived until r', and stratum s would not be inconsistent).
    * Clearly, t' must be entailed by some anti-tuple or tuple in stratum <=s-1 (because we only allow direct user modification of stratum 0).  Inductively following this chain of reasoning, every anti-tuple must have some ground anti-tuple or tuple in stratum 0 (e.g. some member of tuples I or anti-tuples D).
        * '''Case A:''' If the ground for anti-tuple t' is in D, then there is no ground for tuple t in I1, because I1 is all those tuples entailed by EDB \cup I \setminus D.  Thus, t \not\in I1.
        * '''Case B:''' If the ground for anti-tuple t' is in I, then there is no ground for tuple t in I1, by the same reasoning.  Thus, t \not\in I1.
    * Thus, t \not\in I1.  Contradiction in case 2.

 * *Case 3:* t is in both I1 and I2 in timestep i-1, and t is entailed by some tuple in I, or some anti-tuple in D.  Intuitively, this is the case where 'Stratified-DRed" fails to re-derive tuple t.
    * If t is entailed by an anti-tuple in D, then t will be in I2 using a similar argument as above. (Do I need to say more here?)
    * If t is entailed by a tuple in I, then t will be in I2 by definition (it is derived in step 2).
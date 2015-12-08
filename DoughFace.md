<!-- Name: DoughFace -->
<!-- Version: 7 -->
<!-- Last-Modified: 2009/08/04 18:29:23 -->
<!-- Author: palvaro -->
# Doughface Specification

A doughface program is a Datalog program in which every predicate is annotated with a time suffix.  Time suffixes take one of the forms:
 1. N
 2. N + 1
 3. N + r()
 4. an integer

## Syntax

    p(A1.. An)@S
The predicate p() is a truth-valued function over its arguments A1-An, which may be of any type, and S, which is an integer expression referring to the clock time at which the predicate holds, taking one of the three suffix forms above.  Facts and rules in doughface are defined just as in Datalog, with the additional restrictions:

 1. every body predicate may only have the suffix 'N'.
 2. a head predicate may have any suffix 1-3.
 3. a fact must be posited with a constant integer for S, or the special function now().


Rules with the head suffix "N" are called deductive or atemporal rules, and describe all the logical consequences of facts in a given timestep.  Deductive rules may be interpreted as pure Datalog rules by dropping the suffixes, treating all facts that are true in the current timestep as Datalog EDB, and running the rules to fixpoint.

Rules with the head suffix "N+1" are called inductive temporal rules, and describe the relationship between facts in the current timestep and their consequences in the immediate next timestep.  Inductive rules allow us to model persistent state.

Rules with the head suffix "N+r()" are also temporal rules, but unlike inductive rules, they carry no guarantee as to in which timestep, if any, their consequences will become visible.  Such rules, called message rules, allow us to model network messages between nodes: the nodes are likely to have different clock values, and messages may be lost or delayed arbitrarily.



## Semantics

The semantics of programs with only deductive rules are those of Datalog.  An incoming batch of events comprise the EDB.

Programs with inductive rules can be interpreted in two different but semantically equivalent ways.  In the instantaneous time interpretation, we consider the timestamp to be an attribute of each predicate and evaluate the entire history of each tuple (all values of N) in a fixpoint computation.  In the temporal interpretation, the database proceeds in time from fixpoint to fixpoint, incrementing its clock at each.  Within each fixpoint, we consider as ground the union of any events (facts inserted with S = now()), facts induced from the previous timestep via an inductive rule, and any facts produced by a message rule.  The two interpretations differ principally in that in instantaneous time, the derivation of any tuple may be traced back to the initial ground fact, while in the temporal interpretation the notion of inductively-defined persistence means that a tuple's ground may merely be the fact that the tuple existed in the previous timestep.  Hence a tuple that is always true is modeled by a ground fact that is true at a particular moment, and an inductive rule that persists its values across timesteps:


    assembly("wheel",  "spoke")@123;
    assembly(Part, Subpart)@N+1 :-
        assembly(Part, Subpart)@N;
In the example above, assembly("wheel", "spoke") is persistently true starting at timestep 123.


The semantics of a (stratified) doughface program can be expressed via a transformation to Datalog with stratified negation and choice.  Given a doughface program P and a trace T of events and their clock times, the complete state history of the program is given by evaluating a transformed version P' of program P in Datalog.  The transformation from P to P' proceeds as follows:


    For every rule r in P,
      create a rule r' in P'.
      for every predicate p in r, 
        define a predicate p' in r' with the same definition as p, but with an extra integer attribute and no suffix. 
        if the suffix of p is N, write "N" as the last attribute of p'.
        otherwise,
          add the predicate expression "succ(N, S)" to r'
          write "S" as the last attribute of p'
          if the suffix of p is N+r(), 
            add the predicate expression "choose((_), (S))".
            optionally, add a selection expression over N and S (explained below).
          Generate facts to populate the succ() relation in P'.  Abstractly, this is an infinite relation, but can be modeled by a finite successor relation containing: 
            {N, successor(N)} for values of N from 0 up to some constant INFINITY-1, such that \forall t \in P.event_timestamps (t <= INFINITY-1)
            {NEVER, NEVER} where NEVER is a special constant (i.e. -1, where we have defined all valid values of N to be positive).
    
    Convert the events in T to facts in P' by moving the timestamp to the last argument of the predicate.

Executing the resulting Datalog program P' emulates the instantaneous semantics described above for the doughface program P and event trace T.  [DoughFaceRewriteExample Example]

Making the timestamp an attribute of each Datalog tuple is consistent with our interpretation that the timestamp is one of the predicate's arguments.  The doughface fact


    link(host1, host2)@123;

states that host1 links to host2 _only at_ time 123: this is equivalent to making the timestamp an explicit attribute of link:


    link(host1, host2, 123);

The succ() relation models in Datalog the notion of time.  It will often be the case that, while the program execution may be infinite, we are only interested in the program's behavior immediately before, during and immediately after a trace of external events.  Thus it may be useful to model finite executions by statically populating a relation representing the transitions of the system in time.

Choice [1](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.28.4800) [2](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.58.6601) is a nondeterministic, unstratifiable Datalog construct.  Choice captures the axiom of choice, allowing a datalog rule to select an arbitrary element from a set, by specifying an unstratifiable program with as many stable models as there are elements to choose.  In the Datalog rewrite above, we use the choice construct to model the nondeterminism in the receipt time of a message, as well as the possibility that the message is never received (if the tuple {NEVER, NEVER} is chosen).  Choice is also necessary to express constraint maintenance as defined in [DoughfaceOverlog Overlog].
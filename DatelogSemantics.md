<!-- Name: DatelogSemantics -->
<!-- Version: 29 -->
<!-- Last-Modified: 2009/07/24 07:24:57 -->
<!-- Author: palvaro -->
Outline:

 1. Time
 2. Events
 3. Facts and rules
 4. Deduction vs. State Change
 5. Materialization
 6. Location and Asynchrony
 7. Key Constraints.
 8. Examples
 9. Epilogue: Safety and Liveness

-------------------------------------
# Time

Unlike a Datalog program that is evaluated once against a static EDB, a Datelog program is repeatedly evaluated as events stream in from the outside world.  In Overlog, two evaluations of a program may differ because of different stored state or different incoming events, or both or neither.  Two evaluations of a Datelog program are guaranteed to differ, if only in the value of the clock.  

Every reference to a predicate, in a query, rule or fact, includes a meta-attribute indicating the clock time at which the predicate holds.  It turns out that we will never need to actually write a constant for this clock time: assuming a function now() that returns the current fixpoint sequence number, we can model all events as facts @now(), and all queries as queries @now().  Rules will only refer to a time variable.

# Events

A fact in datalog is a ground value: a bodyless head with no variable attributes.  i.e.,


    likes("peter", "swimming");
indicates the ground truth that peter likes swimming. In Datelog, all predicates have a meta-attribute indicating the logical clock time at which the predicate is true.  Thus we might have:

    likes("peter", "swimming")@1;
At logical clock tick 1, or the program's first fixpoint, this statement functions like a fact: it provides ground for, potentially, a set of inferences:

    plan(Person, Activity, Day)@N :-
        likes(Person, Activity)@N,
        freetime(Person, Day)@N;

if we also have 

    freetime("peter", "tuesday")@1;
then we can infer

    plan("peter", "swimming", "tuesday")@1;


# Facts and Rules

But we cannot infer the above plan tuple at clock tick 2: its ground (likes, freetime) are only true at clock tick 1.  Those predicates represent a restricted type of fact that is only instantaneously true: we will call these events.  To make a persistent fact that behaves more like we'd expect, we'd want to say something like:

    likes("peter", "swimming")@N;
i.e., peter likes swimming at any time N.  This is clearly an unsafe rule: how do we define N?  However, we can safely define a persistent fact even over infinite logical time via an inductive rule and a basis:

    likes("peter", "swimming")@N+1 :-
        likes("peter", "swimming"@N;
    
    likes("peter", "swimming")@1;
We call rules with body timestamps N and head timestamps N+1 _temporal_ rules: such rules state a constraint that holds across time steps.  We will not consider (at least for now) all the arcane possibilities offered by the language, such as arbitrary arithmetic over N, disjoint body time variables, or constant time values in rules.

For more generality, we can make any tuple in the likes() relation persistent:

    likes(Person, Activity)@N+1 :-
        likes(Person, Activity)@N;
i.e., a Person likes an activity at a time if they ever liked that activity.  What is missing is a way to indicate that a person no longer likes an activity: how do we delete tuples from likes()?  By convention, we'll create a shadow predicate del_p for every predicate p, and treat del_p as the set of tuples that should be excluded from p if they exist.  We'll make our persistence rule above deletion-aware by using datalog negation:

    likes(Person, Activity)@N+1 :-
        likes(Person, Activity)@N, 
        notin del_likes(Person, Activity)@N;
i.e., a Person likes an activity at a time if they liked it in the previous timestep, and did not delete it in that timestep.  consider the complete program:


    likes(Person, Activity)@N+1 :-
        likes(Person, Activity)@N, 
        notin del_likes(Person, Activity)@N;
    
    likes("peter", "swimming")@10;
    del_likes("peter", "swimming")@37;
This is unrealistic, of course, because of the hardcoded times in the events.  In reality, these events would be automatically assigned timestamps, and would be separated in time; peter likes swimming, at at some point in the future he stops liking it.  It is easy to see that the output of a query against likes() will depend on the query's timestamp.  Specifically, likes()@N has a tuple iff 10 <= N <=37.


# Deduction vs. State Change

[under construction]

Datelog operates in two modes:

 1. Deduction.  When the time variables in the head and body agree, the interpretation of the rule is pure Datalog.  In the current timestep, all nonempty tables are treated as EDB, all predicates on the LHS of rules are treated as IDB, and semi-naive evaluation can proceed.  Unlike the heads of event rules in [OverlogEventExample Overlog], which are true only when a delta fires in their body (and all body clauses are true), Datelog deduction rules are evaluated at each fixpoint, and behave like true IDB or database views.

 2. Transition.  When the head time variable is N+1, the interpretation of the rule is as a state transition.  Although a typical transition rule appears to be recursive in its head, recursive computation is not carried out because, in principle, the predicate in the head is distinct from the predicate in the body (in time).  In transition rules, the distinction between EDB and IDB evaporates -- or to put it another way, "any" predicate in the head of a transition rule is IDB in this timestep and EDB in a subsequent one.  

There are a few canonical examples of such rules, that can in general express:
  * basic persistence
  * key constraint maintenance
  * sequence logic



# Materialization

(the below is broken.  delete me)

Recall the rule defining plan().  Unlike the rule defining likes(), the time variables are the same in the head and body.  We'll call such rules -- which define constraints that hold within a fixpoint -- atemporal rules.  Atemporal rules are like database views; they are pure derivation from known facts at the current timestep.  One wonders about materialized views (the hard state rules in boon's thesis): we want something derived yet stored.  In general, I feel it's best to make this performance/space tradeoff in a way that's orthogonal to the semantic interpretation of rules...  a naive Datelog view materialization would begin with something like: 

    r1
    plan(Person, Activity, Day)@N :-
        likes(Person, Activity)@N,
        freetime(Person, Day)@N;
    
    r2
    plan(Person, Activity, Day)@N+1 :-
        plan(Person, Activity, Day)@N,
        notin del_plan(Person, Activity, Day)@N;
But this doesn't work: if we delete  likes("peter", "swimming")@456, then from 457 on the tuple("peter", "swimming", "tuesday") is no longer supported by r1, but is still supported by r2 -- we have no view maintenance.  But we can get around this by adding some supplementary rules:

    del_plan(Person, Activity, Day)@N :-
        del_plan(Person, Activity, Day)@N,
        del_likes(Person, Activity)@N;
    
    del_plan(Person, Activity, Day)@N :-
        del_plan(Person, Activity, Day)@N,
        del_freetime(Person, Activity)@N;
i.e., for any tuple deleted from likes() or freetime(), delete any tuples from plan that COULD have been derived by it.  If there are other derivations, r1 will re-derive them.


# Key Constraints

tbd.

# Location and Asynchrony

## What happens to time, given space?
The ping-pong program is the simplest Overlog program we can imagine that exercises networking:


    ping(@A, B) :-
        event(@B);
    
    ping(@A, B) :-
        pong(@B, A);
    
    pong(@B, A) :-
        ping(@A, B);

In Datelog, it might look something like this:

    ping(@A, B)@N+1 :-
        event(@B)@N;
    
    ping(@A, B)@N+1 :-
        pong(@B, A)@N;
    
    pong(@B, A)@N+1 :-
        ping(@A, B)@N;

It wasn't immediately clear how to deal with network rules in the temporal language.  It's honest of us to admit that the effect of a network rule occurs "in the future".  But the semantics of the above program are clearly different than:

    i(A)@N+1 :-
        e(A)@N;
    
    i(A)@N+1 :-
        o(A)@N;
    
    o(A)N+1 :-
        i(A)@N;
The second program defines a model where, assuming WLOG that the initial e(A) is at an odd time step, i(A) is true at even time steps and o(A) is true at odd timesteps.  This contract is strict: we need strict guarantees for persistence in the normal case.  If we're really going to be honest about this, we need to admit:

    ping(@A, B)@N+M :-
        pong(@B)@N;
    
    pong(@B, A)@N+M :-
        ping(@A, B)@N;

where M is an unknown variable.  the runtime at the receiver, let's say, fills it in.  As long a M > 0, the rule is still "true" in some global sense.

It is time to draw some conjectures:

=== Conjecture 1: === 

to enforce M > 0 (at the destination), we would basically be implementing a [lamport clock](http://en.wikipedia.org/wiki/Lamport_timestamps).  

This would be costly to enforce, but would give the global program, potentially, a meaningful temporo-causual interpretation.

=== Conjecture 2 === We can model synchronous distributed systems by 
 1. assuming a constant M (it can be 1) 
 2. associating M with a real time bound.   

=== Conjecture 3 === For asynchronous systems, we must admit 
 1. any arbitrary M.
 2. an arbitrary mapping between M and real time

## Failure
Of course the elephant in the room is failures.  We need to admit that any rule (using # for the location specifier)


    p(#X, Z)@N+M :-
        q(#Y, Z), 
        link(#Y, X);

should really be read


    possibly_p(#X, Z)@N+M :-
        q(#Y, Z), 
        link(#Y, X);
    
    p(X, Y) :-
        possibly_p(X, Y),
        !fail(X);

where fail() is an imaginary predicate that is sometimes true.  A proof of the correctness  of an implementation would have to admit executions in which fail() was true without sacrificing safety (but possibly sacrificing liveness).

(As Joe points out, a much cleaner formulation of the above is to simply admit that M may be infinite.)

# Safety and Liveness

Maintaining local safety invariants is straightforward: our semantics enforce a clear distinction between inferences in the current timestep and effects visible in the next.
The guarantee of @N+1 in the head is that no subsequent fixpoint can occur without seeing the effects: they are atomic wrt this fixpoint.  A program like "p@N+1 :- p@N; p@1;" establishes a (trivially) stable predicate.

Maintaining global invariants is harder, and it boils down to failures.  In general, we rely on some protocol (a protocol is a specification of local state, invariants, and message rules) to ensure that enough global state is communicated to confirm that the global invariant holds.  Protocols proceed across potentially many fixpoints, hence the approximation of global state may be incomplete at any fixpoint.  Safety is enforced not through atomic rule evaluation as in the local case, but through the correctness of the protocol.  In general, the pattern is that we synchronize though an aggregate function like count: although many fixpoints pass, the relevant system state is guaranteed not to transition till a condition is met.

Enforcing a liveness property is much harder.  We want to state properties that hold not FOR ALL fixpoints, but properties that, if they hold, may only do so for a BOUNDED number of fixpoints.  Examples of liveness properties could include:

 1. if a request is submitted, it is eventually considered
 2. if a value is committed, everyone eventually sees it.
 3. a leader is eventually elected

Indeed, it's hard to express a liveness property without using the word "eventually".  According to [Lamport](http://portal.acm.org/citation.cfm?id=567463), linear temporal logics (LTL) include a "sometime" operator that directly expresses this property.  In general, we want to be able to show that:

 1. the program will continue to take actions (this is guaranteed via timer relations)
 2. each action brings the program closer to correction of the liveness property.


# Evaluation

tbd.


# Examples

 1. [DatelogTwoPc 2 Phase Commit ]

 2. [MaxPlanck P2 ambiguities ] from the Max Planck Institute paper
 
 3. [DatelogSequences Sequences] -- these work really well!
 
 4. [DatelogHeartbeats Heartbeats] and real time.

 5. [DatelogPaths Paths and links]
 
 6. [DatelogKeys Keys] (incomplete)

 7. [DatelogPeeTwo P2 rule semantics] Boon's various rule types and their storage semantics.

 8. good old [DatelogSemaphores semaphores]

# Macro language?

== Time == 

The generality of these semantics was useful to talk about network asynchrony, and to reason about an imaginary implementation that held history, but we've never made any use of this generality in the syntax.  Two types of rules were given in our example programs:

 1. rules with a single time variable, N.
 2. rules with a variable, N, in the body, and the expression N+1 in the head.
 3. (network) rules with a variable, N, in the body, and the expression N+M in the head.

The first and most obvious syntactic simplification that we can make is:

 1. in all 3 cases, omit the time variable.
 2. for the second case, include a hint (i.e. "next").
 3. for the third case, include a hint (i.e. "net").  This is not strictly necessary, as it is inferable from the agreement of location-marked variables. 

 

== table types? == 

 1. table 
 2. message buffer
 3. sequence
 4. state tuple

== modularization == 

It occurs to me that it might be helpful to require rules to be specified together: a specification includes, for a given relation:

 1. the types of its attributes
 2. all the rules that may derive a tuple in the relation in the current timestep.
 3. all the transition rules that may hold on a tuple between the current and next timesteps
 4. all the network rules that may cause a tuple to be placed in another node's relation.

If (3) is empty, the table does not need to be stored at all.  If the transition rules are in the canonical form


    p@N+1 :-
        p@N,
        notin del_p@N;

then tuples may be stored unless there is a delta on del_p (obviously).
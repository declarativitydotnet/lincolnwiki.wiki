<!-- Name: PatternsTutorialFootnoteOne -->
<!-- Version: 1 -->
<!-- Last-Modified: 2009/05/05 05:45:12 -->
<!-- Author: palvaro -->
Keeping this promise is not cut-and-dried: often, we want to be able to express recursive computations that DO consider their own effects and run until fixpoint; 


    path(A, B) :-
         link(A, B);
    
    path(A, C) :-
         link(A, B),
         path(B, C);

Computing the transitive closure of the link graph is a classic example of a fixpoint computation, as is the datalog solution to the parts explosion problem:


    base
    component(Part, Subpart) :-
         assembly(Part, Subpart);
    
    inductive
    component(Part, Subpart) :-
         assembly(Part, Intermediate),
         component(Intermediate, Subpart);

In such cases, we can logically evaluate the rule by proceeding in a series of rounds, inserting into component as we go, and reevaluating the rule on the basis of the new component rows at each step, till no new inferences are drawn (ie, we have reached fixpoint where f(<set>) = <set>).  This is the key to the (turing complete) computational power of datalog languages, and It works precisely BECAUSE the rule sees its own deltas to component during fixpoint computation.  There is something broken about the current version of datalog, in that given a rule that is recursive in its head: 


    p(A, B) :-
         p(A, C),
         q(C, B);

it is not immediately clear whether it is a deductive rule or a state-update rule.  

## Quick Diversion

A pure Datalog environment consists of a program P and a database EDB.  The EDB or extensional database consists of a set of predicates, each of which has a static assignment of tuples.  The program is a set of rules that define an additional set of predicates, the IDB, whose contents are inferred from the application of the rules to an EDB.  We evaluate a Datalog program over a given EDB by inserting into the IDB predicates in rule heads the logical conclusions drawn from the rule bodies, when they evaluate to true.  The resulting new IDB tuples may cause rules that were recursive in their predicates to evaluate to true again -- the process continues till no new tuples are inferred.

Bearing in mind this evaluation strategy, you can think of a Datalog program (logicians might disagree) as an event-driven program.  Take the parts explosion problem.  We'll rewrite it into an explicitly event-driven program, by applying this algorithm:

 1. for every predicate P of every rule, create a new rule with the same definition, but with P replaced with DELTA-P.

The interpretation is that the rule is evaluated only when there are events relating to P.



    base
    component(Part, Subpart) :-
         DELTA-assembly(Part, Subpart);
    
    inductive1
    component(Part, Subpart) :-
         DELTA-assembly(Part, Intermediate),
         component(Intermediate, Subpart);
    
    inductive2
    component(Part, Subpart) :-
         assembly(Part, Intermediate),
         DELTA-component(Intermediate, Subpart);



First, we get the instantaneous event of the EDB tuples appearing in assembly(): for each, we evaluate the rule "base" and insert the projected tuples into components().  Inductive1 is also evaluated, but because parts() is empty, no tuples from the assembly() events evaluate to true with respect to the rest of the body.  Those tuples inserted into components() (the delta set) are then treated as a batch of events that can be processed by inductive2.  Many succeed in the join with the assembly() relation, and new tuples are inserted into component().  These are evaluated as a new batch of events, and so on, until no new tuples are inserted.

This trick isn't interesting in itself (we already had good ways to interpret the meaning of datalog programs), but it gives us a way to generalize datalog rules for a world in which the EDB is not static, but changing over time.  Just as we did in the above example, we process a batch of new tuples in each fixpoint computation.  But unlike the above example, which considers only the instantaneous event of initialization, and the events which were its consequences, we allow time to progress as a sequence of logical clock ticks, during which we consider as input:

 1. network messages
 2. clock predicates
 3. insertion of tuples by the host language

Given an input batch of tuples, we freeze time and evaluate the program over the union of the EDB and the new batch of tuples.  By convention, these are declared as event predicates (so that the rows will exist only for the duration of the current fixpoint and will not affect the EDB except through inference, but this is not mandatory; we can make a predicate representing a network message be materialized).   The program runs to fixpoint, generating new IDB tuples, some of which indicate (through their location specifiers) that they are network tuples.  Following fixpoint, the following operations are performed:

 1. persistent tables are written to disk.
 2. network messages are sent.
 3. changes to materialized tables are written back to the local EDB.
 4. host language callbacks may be invoked.

Of course, since we froze time, a new batch of events has buffered up.  We advance the logical clock and continue the process.


## Distinguishing State Update From Recursion


Recall our ambiguous program from the previous section:


    p(A, B) :-
         p(A, C),
         q(C, B);

Is p intended to capture a transitive closure computation over q?  Or is q an event that is intermittently true, such that the positive evaluation of the rule should change the second attribute of p to the second attribute of q?  To answer this, we need to consider the type of q.  If q is an event table, then the latter is the only possible interpretation, because ....

If it is the latter, Overlog provides a language feature that allows the programmer to hard-wire the desired delta-rewritten rule
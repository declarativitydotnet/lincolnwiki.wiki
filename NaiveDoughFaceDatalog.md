<!-- Name: NaiveDoughFaceDatalog -->
<!-- Version: 3 -->
<!-- Last-Modified: 2009/08/04 18:27:46 -->
<!-- Author: palvaro -->
# Naive constraint maintenance for doughface

||EDB||Those tables that have extent at the start of clock tick N; i.e., before any deductions.||
||IDB||Derived tables||


    EDB ----deduction----> IDB ----induction----> EDB_next
                            |_^
    
            1                2             3
In this model,  constraint maintenance is carried out in a straightforward fashion in phase 3.  The IDB could easily have key violations (as it does now), but they are guaranteed not to persist into the next timestep.

## Why doesn't this work?

Take the relation 

    p(A, B) 
(ie, A is the primary key)

and the program:

    f(B)@N :- p(B)@N;
    p(A, B)@N :- q(A, B)@N;
    p(A, B)@N :- r(B, A)@N;
    
    q(1, 2)@1;
    r(4, 1)@1;
    
    // it doesn't matter whether q or r is materialized... p is sticky.
    p(A, B)@N+1 :-
        p(A, B)@N,
        choose((A), (B)),
        notin del_p(A, B)@N;

There are two problems with this: 
 1. At the end of fixpoint, f = {2}, {4}, where it should really have only one value.  
 2. The choose() construct takes picks a random element such that A |--> B.  An old (persisted) value could keep getting chosen.  Overlog semantics should give us some random element from among the most recent derivations.


We have to admit another level of indirection.

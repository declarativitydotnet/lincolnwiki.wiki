<!-- Name: DoughfaceOverlog -->
<!-- Version: 9 -->
<!-- Last-Modified: 2009/09/29 05:00:56 -->
<!-- Author: palvaro -->
# Translating Overlog to doughface

Some discussion of why a simpler approach to the translation from Overlog to doughface is insufficient can be found [NaiveDoughFaceDatalog here].

## Special predicates

For any predicate p in what would have been an Overlog program, we may have:

||p@X||The EDB predicate indicating the initial ground.||
||co_p@N||The carryover ground for p.||
||ri_p@N||The reckless inflationary predicate for p.||
||del_p@N||Deduced deletions for p.||
||i_p@N||The "final", consistent IDB predicate for p.||

## Overlog table definitions

A table in Overlog can be described by the tuple

T(n, A, K)

||n||the name of the table||
||A||the (ordered) list of Attribute types||
||K||the set of indices into A, collectively defining the primary key of the table||


if K != EMPTYSET, the table is materialized.


## Rewrite

Given an Overlog program P and a set of table definitions, each given as T(n, A, K), output a doughface program P' containing all the statements in the numbered lines below:


    For every predicate n in P with table definition {n, A, K}
      1.) ri_n@N :- e_n@N
      if K is nonempty, divide the indices of A into two disjoint sets X and Y s.t. 
        X = alphabet(K)
        Z = alphabet(indices(A))
        Y = Z - X
          (where alphabet() is a function mapping a list of integers to a list of uppercase letters.)
        1a.) i_n(Z)@N :- ri_n(Z)@N, choose((X), (Y));
        2a.) pk_n(X)@N :- ri_n(Z)@N;
        3a.) i_n(Z)@N :- co_n@N, notin pk_n@N;
        4a.) co_n@N+1 :- i_n@N, notin del_n@N;
      otherwise
        1b.) i_n@N :- co_n@N;
        2b.) i_n@N :- ri_n@N;
      2.)  Perform the consistent IDB rewrite on P:
        - for all predicates that are mutually recursive with n, replace all occurrences of p with ri_n;
        - for all predicates stratified above n, replace all occurrences of n with i_n.
      

 * (1) Ensure that all events are placed in the inflationary IDB.
 * (1a) After completing evaluation on the stratum for ri_n, choose a subset (only proper if there are key violations) S of ri_n such that
  * each assignment of values to the key attributes X only occurs once in S
  * the values of the non-key attributes Y are functionally dependent on X
 * (2a) Project out the key columns.
 * (3a) Place any facts induced from the previous timestep into the consistent IDB i_n for the current timestep, provided their key columns X do not appear in the key projection pk_n.
 * (4a) Induce into the next timestep any consistent IDB tuples from the current timestep, provided we have not deduced their deletion in this timestep.

The rewritten program will follow this stratification: 

    (e_n, co_n) --> (ri_n, mr(n, depends(P, n)) --> (i_n, del_n, depends(P, n)) --> (co_n')

[OverlogDoughfaceRewrite Example]

The above rewrite ensures that the semantics associated with materialization and key constraint maintenance in the Overlog program are precisely mimicked in the doughface translation.  In particular, this means that:
 1. If there are any keys defined on the table, tuples persist, once inserted, until they are deleted.  This is captured by (3a).
 2. In the event of a key conflict, 
  1. If a tuple carried over from a previous timestep conflicts with a new tuple, the old one is not included in the new consistent IDB (3a).
  2. If there are multiple conflicting new tuples, one of them is chosen arbitrarily (1a).

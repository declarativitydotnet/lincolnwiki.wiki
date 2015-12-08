<!-- Name: DedalusAcid -->
<!-- Version: 8 -->
<!-- Last-Modified: 2010/05/23 21:01:39 -->
<!-- Author: palvaro -->
# Algebraic properties and Dedalus

## Formalization

Commutativity and associativity are properties of binary operators, and idempotence is a property of n-ary operators.  In order to be precise, we need to formalize this in terms of an algebra over Dedalus: what are the operators, what are the operands?

 1. Operands are tuples, not necessarily from the same relation, associated with 'external input'.  Let T be the set of predicate names in a program P.  We can partition T into two disjoint sets:
  * async tables, that appear in the head of at least one async rule
  * all tables that are not async
 2. The "operator" is the evaluation of a program P, with respect to some output relation o, given a state S and its two operands A and B, and captures are quinternary relation (A, B, P, S, o).
 
E.g., [[Image(opex.png)]] denotes the operation of applying tuples A and B in sequence to a database S with program P.  Because in general the program will always be clear from context, we will write:

[[Image(opex2.png)]]

Skipping ahead, the end goal is to also universally quantify over the o parameter.

[[Image(opex3.png)]]

This is clearly hard to establish, but with it, we may claim of tuples coming in off the network that:

 1. A and B commute iff [[Image(commute.png)]]

 2. A and B associate iff  [[Image(associate.png)]]
 3. A is idempotent iff [[Image(idempote.png)]]

== Intuition == 

Why do we care?  A refresher:

 1. if two tuples commute, they may be reordered in transmission. 
 2. if two tuples associate, we may preaggregate them...?
 3. if a tuple is idempotent, we can allow the transmission medium to support "at least once" delivery semantics.




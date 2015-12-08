<!-- Name: DedalusFunctions -->
<!-- Version: 8 -->
<!-- Last-Modified: 2010/01/25 07:32:30 -->
<!-- Author: palvaro -->
We describe functions not in order to change the expressivity of the language, but as a structuring technique.

Consider a function f from boys to dogs.

Dog = f(Boy)

Intuitively (with freedom of assumption about the existence of built-in predicates), this is a shorthand for a predicate

pairing(Dog, Boy)

for which 
* we happen to always know that the binding pattern is fb.
* we have an existence constraint, which says that for every element x in the "domain of f" we have an f(x), ie a pairing(_, Boy).
* we have a uniqueness constraint, that such a row is unique:

[[Image(f1.png)]]

* if we consider the passage of time, for pure functions the formula above (and the existence rule) must be also universally quantified over time.

It's easy to enforce these constraints at runtime

[[Image(f2.png)]]

[[Image(f3.png)]]


but this is insufficient: we want static checks (and it's hard to do the universal quantification over time in Dedalus).

...

Two thoughts:

1. The uniqueness constraint is equivalent to saying that a functional dependency  must exist (e.g.  on pairing().
2. Over a table so constrained, choice is a no-op.


-------------------------

Consider a 'functional' predicate fp  (satisfying the constraints above) and a set of predicates

[[Image(f4.png)]]

If S = {}, fp is EDB and a "pure function" if args(fp) = pk(fp), ie if the set of fp's attributes that are the arguments of its functional representation are the primary key of the relation.  That is, if we have a functional representation

Z = sum(X, Y);

then we must have 

sum(Z, X, Y);

Otherwise, we know it is a "pure function" if we can infer the functional dependency from the subset of the program and EDB related to predicates in S.  For example, if all joins are foreign-key joins...  (when else?  choice can enforce an FD...)

What does a foreign key constraint look like in Datalog anyway?  Again, it's easily (but insufficiently) expressed as a runtime check.  If we have a table fktab(D, E) with B a foreign key to pairing(D, B), 

[[Image(f5.png)]]

[[Image(f6.png)]]


In summary, we may treat a predicate as a function if the appropriate FD ( [[Image(f7.png)]] ) exists or may be inferred, and we enforce the existence constraint.  

------------------------------------------
Do we achieve anything here?  We can hide the implementation of f() in terms of pairing(), and perhaps this is desirable.  We ensure that invoking the dataflow in a scalar context is safe and reasonable; ie Foo = f(Bar) will assign exactly one value to foo (if bar is in the domain of f()).  We assume (for now) that our knowledge of the binding pattern will make magic sets evaluation simpler: we have the unique binding property without needing to perform any rewrites.  So how does encapsulation work?

    function sp(X, Y) { 
        path(X, Y, X, 1) :- link(X, Y);
        path(X, Y, P_old + X, C_old + 1) :- link(X, Z), path(Z, Y, P_old, C_old);
        min_path(X, Y, min<C>) :- path(X, Y, _, C);
        shortest_path(X, Y, P) :- path(X, Y, P, C), min_path(X, Y, C), choose((X, Y), (P));
    } return P from shortest_path(X, Y, P);
Intuition: we'd like to express the predicate shortest_path as a function.  For now, assume that link is static.  So P = sp(X, Y) is the syntax for the function (though we can imagine doing something 2nd order and parameterizing link).

We know that (X, Y) functionally determines P in shortest path (trivially) because of choose(), which we actually needed to do because there may have been more than one path from X to Y with the same, lowest cost.  If we ignore this edge case and assume that (X, Y, C) -> P, we get the FD here and maintain it by joining min_path, which has (X, Y) -> C.

Assume towards a contradiction that there are two tuples in shortest_path with the same values for (X, Y) and different values for P.  min_path must have contributed a tuple to both derivations, and since min_path has the FD (X, Y) -> C, it must have contributed the same tuple to both derivations.  But given the FD (X, Y, C) -> P on path, there is only one tuple in path with which the min_path tuple could have joined on X, Y, C.  Hence the two derivations produce the same tuple.

Again, we don't need to go to the trouble of the proof with the rule as given above, as choice takes care of it enforcing the FD for us at the last step of any derivation.  Again, observe that if the FD (X, Y, C) -> P already held over path(), then choice is a no-op.

<!-- Name: DedalusFunctionPage -->
<!-- Version: 11 -->
<!-- Last-Modified: 2010/01/26 00:31:31 -->
<!-- Author: palvaro -->
# Functions in Dedalus

## Early notes
[DedalusFunctions function notes]

[DedalusIdempotence idempotence notes]

## It's an ugly world
[[Image(functions.pdf)]]

== Definitions == 

A Dedalus function is a tuple {o, C, i, A}

 * o - an output relation consisting of exactly the parameters of the function and its return value (as the final attribute).
 * i - an (optional) input relation containing exactly the binding parameters of the function.
 * C - the "private" code of the function.  predicates declared in the function are uniquely renamed so as to be invisible to the rest of the program.
 * A - a set of attributes.  With the exception of (1), the system will set these and the user should override them only with great care.

  1. 'function':  (perhaps implied and mandatory).  For all inputs (parameters and external relations (eg, link)), in the output relation o {Args} -> Ret; ie, [[Image(ffd.png)]].  This is discussed in great detail in the [DedalusFunctions function notes].
  2. 'idempotent': the effect of calling the function once is the same as calling it more than once.  This is of course open to interpretation; an HTTP get is considered to be an idempotent operation, but 1.) a web page may display the local time and hence be different each time, and 2.) an HTTP get request is typically individually logged at the server.  The idea is that the calling of the function does not directly affect (subsequent) calls; the I/O relation is unaffected by function invocations.
  3. 'pure': the function is referentially transparent wrt its output; at any 'time' it is the same function.
  4. 'side-effecting':  the obvious meaning.


Predicates declared outside C maybe referenced or 'used' in C, with the following restrictions:

 1. If external predicates appear in the body of any rules in C, then the "pure" annotation will not be set.
 2. If external predicates appear in the head, the "side-effecting" annotation will be set.
 3. If, in the RGG of the global program, a function is included is a subgraph of a cyclic component, the "idempotent" annotation will not be set.

(nomenclature: consider the set S of side-effecting functions, the set I of idempotent functions and the set P of (mathematically) 'pure' functions.  Their intersection  may be non-empty (e.g., consider the static but logging HTTP server), and strictly P \subset I)

## Example


    function sp(X, Y) { 
        define(path, {string, string, string, int8});
        define(min_path, {string, string, int8});
        define(shortest_path, {string, string, string});
        use(link);
    
        path(X, Y, X, 1) :- link(X, Y);
        path(X, Y, P_old + X, C_old + 1) :- link(X, Z), path(Z, Y, P_old, C_old);
        min_path(X, Y, min<C>) :- path(X, Y, _, C);
        shortest_path(X, Y, P) :- path(X, Y, P, C), min_path(X, Y, C), choose((X, Y), (P));
    } return P from shortest_path(X, Y, P);


Because the function 'uses' the external predicate link, it will not be marked 'pure.'   The author may have domain knowledge, however, that link is static, and may mark the function "pure" anyway.  We can probably do better than this with global analysis.

The predicate _sp_ does not occur in the private function text, so the function will be marked 'idempotent.'   It is easy to see that we can do this: the function cannot be a part of a cycle in the global graph if it does not have an input relation.  

If _sp_ does occur in the text, the function will only be marked 'idempotent' if _sp_ does not transitively depend on _shortest_path._

In any case, the deductive database system should automatically add these rules to the function block:


    fail :- shortest_path(X, Y, P1), shortest_path(X, Y, P2), P1 != P2;
    fail :- sp(X, Y), notin shortest_path(X, Y, _);

Fail has the usual meaning: abort execution, or at the very least cause the function call to fail.  The second constraint is too strict if we wish to allow partial functions.  Perhaps it should be added only if the user specifies that the function is 'complete.'
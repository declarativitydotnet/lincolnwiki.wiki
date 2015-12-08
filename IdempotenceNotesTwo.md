<!-- Name: IdempotenceNotesTwo -->
<!-- Version: 1 -->
<!-- Last-Modified: 2010/01/25 23:30:32 -->
<!-- Author: palvaro -->
two idempotent mechanisms for update:

1: (me) message contains an update descriptor and an identifier representing the version of the data structure that should be updated.
2: (joe) message contains an update descriptor and a unique identifier.  the server executes each update exactly once and retains the identifier.

comments:

the former is strictly more complex.  it is basically the test-and-set pattern, which is atomic wrt visibility, and is also always idempotent if the update changes the version (and is appropriately reentrant).

the latter is simpler and pure.  could the same check detect the property in both?



for example:

1. 

    // sender
    update_msg(@Server, Client, Id, Update)@async :-
      current(@Client, Struct, Id),
      update(@Client, Struct, Update),
      server(@Client, Server);
    
    
    struct_update(Server,
      // unify current version with client's expected version
      structure(Server, Id),
      update_msg(Server, Client, Id, Update),  
  
  



wait.  start with the simplest possible example: the identity function.  two different (equivalent) ways of representing a dedalus/datalog program/subprogram implementing the identity function are:

1. as a query; X = id(Y) is sugar for a predicate id'(X, Y) with FD Y->X, which could be an explicit constraint (eg, if id' is EDB) or an inferred one.
2. as a dataflow, eg with source id_in(Y) and sink id_out(X).

observations:

* at a high level, the second looks like a more procedural version of the first.  in fact, a magic sets rewrite would do something very similar.  
* on the other hand, the first is clearly read-only, hence idempotent, and pure (modulo time, since the predicates referenced by the query might change), while the second could clearly be side-effecting, non-idempotent, etc.
* on the surface, they seem to be describing different things: querying 'known' data vs. computing potentially unknown data.  But in function-free Datalog (or Dedalus), 'computation' is just a shorthand for derivation, and in fact no constant is ever "computed" by definition.  
* so the forms are not different in a fundamental way.  the second is an implementation of the first; were this implementation carried out automatically by an optimizer, it would be reasonable to expect that the rewritten program would remain read-only, etc. 

here's a way of looking at it.  the minimal necessary definition of a function includes a definition of the sink table.  optionally a definition will also include a source table (representing the binding of the arguments), and a set of annotations (indicating, for example, whether the defined function is in fact functional (existence and uniqueness of result), side-effecting, idempotent, pure, etc).  it would be nice to automatically detect some or all of these properties, or conversely, to belie stated properties.

in Dedalus, we have an ever-evolving trace that contains all constants that could possibly be passed into a 'function' at a given point in time.  we posit a dynamically-defined predicate domain() which contains all constant symbols occurrring in the EDB trace.  so the definition of id() is

    id(X, X) :- domain(X);
hence id() is well defined as a "query" (though this does not preclude a magic sets rewrite to push down the relevant constant).  and in fact, in dedalus, the integers are all part of the herbrand universe...  but this is not so for, for example, the reals.  with an explicit IN relation:

    pure function id(X) {
        id_out(X, X) :- id_in(X);
    } return X from id_out(X, X);
    
    
    idempotent function shortest_path(X, Y) {
        path(A, B) :- link(A, B);
        [...]
    } return P from id_out(X, Y, P);

the system should warn us if we say the above function is pure, b/c link is EDB and could be inserted into.
it should also warn us if we don't say the function is idempotent; we know it is, b/c
    1. it has only deductive rules, AND
    2. the predicates it defines are scoped; ie they cannot occur in the bodies of rules outside this function definition.


<!-- Name: ErlangSpj -->
<!-- Version: 2 -->
<!-- Last-Modified: 2010/10/13 18:36:06 -->
<!-- Author: jmh -->
Erlang has this great "list comprehension" thing that you can use to write any nonrecursive Datalog query:

path(A,B) <- link(A,C), path(C,B). in Erlang, without recursion:


    path() ->
       [{element(1,X), element(2,Y)} || X <- Link, Y <- Path, element(2,X) == element(1,Y)].

Unfortunately if we try to write recursive rules in the obvious way, we discover it starts looking like top-down evaluation:
(This example probably doesn't compile)


    path() ->
       [{element(1,X), element(2,Y)} || X <- link(), Y <- path(), element(2,X) == element(1,Y)].

But we can convert top-down to bottom-up by passing around state, right?

    % base case
    path([], []) ->
        path(link(), []);
    % termination of seminaive case
    path([], PathResult) ->
        PathResult;
    % inductive case
    path(ThisIter, PathResult) ->
        path([{element(1,X), element(2,Y)} || X <- link(), Y <- ThisIter, element(2,X) == element(1,Y)], PathResult ++ ThisIter).

Still a problem with cyclic routes...  Should be easy to fix by introducing some set-ness.
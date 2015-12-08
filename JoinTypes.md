<!-- Name: JoinTypes -->
<!-- Version: 6 -->
<!-- Last-Modified: 2010/11/05 00:17:12 -->
<!-- Author: wrm -->
# F->T->F ⋈ T->F

## Non-deterministic example

### "committed choice"

"bar(X,Y)" is F->T->F; "!foo(X,Y)" is T->F


     persist[foo].
     foo(X,Y)@next <- !foo(X,_), bar(X,Y).
     bar(X,Y)@async <- bar_edb(X,Y).

Note that the output of this example is a predicate that goes from F->T, but is non-deterministic.  This suggests that we can't simplify the output of a join.  In other words, we can't really call "foo" a F->T predicate, because that obscures the fact it's non-deterministic.  A question here is whether the term "F->T ND" is sufficient to describe "foo".

## Deterministic examples

These examples should be deterministic for any EDB without any constraints or assumptions on the content of the EDB (such as "X has a functional dependency on Y in predicate p" or "there is only ever one element in predicate q").

### "committed choice with trivial FD"

"bar(X,Y)" is F->T->F; "!foo(X,Y)" is T->F


     persist[foo].
     foo(X,Y)@next <- !foo(X,Y), bar(X,Y).
     bar(X,Y)@async <- bar_edb(X,Y).

At this point, we may think that there's something fundamental about the combination of "!" and "_", since that thing was in the non-deterministic example, and missing from the deterministic example.  Below we present a beefed-up deterministic example that still uses "!" and "_".

### "committed choice over sorted order"

"bar(X,Y)" is F->T->F; "!foo(X,Y)" is T->F


     //for every X, sort bar_edb
     not_adj(X,Y1,Y3) <- bar_edb(X,Y1), bar_edb(X,Y2), bar_edb(X,Y3), Y1 < Y2, Y2 < Y3. //which elements aren't adjacent in sorted order?
     adj(X,Y1,Y3) <- !not_adj(X,Y1,Y3), bar_edb(X,Y1), bar_edb(X,Y3). //adjacent elements are those elements that aren't not adjacent
     adj_q(X,Y1,Y3)@async <- adj(X,Y1,Y3). //enqueue adjacency information at the destination
    
     //coordination logic to make sure the full sorted order made it across the async boundary
     count_adj(X,count<Y1,Y3>)@async <- adj(X,Y1,Y3). //count up at the source where we sort (& send count to dest)
     count_adj_q(X,count<Y1,Y3>) <- adj_q(X,Y1,Y3). //count up at the destination
     all_adj_received(X) <- count_adj_q(X,C), count_adj(X,C). //compare source & dest count
    
     //at each timestamp, dequeue the next edge in the sorted order
     adj_q(X,Y1,Y3)@next <- adj_q(X,Y1,Y3), !adj_dq(X,Y1,Y3).
     adj_dq(X,Y1,Y3)@next <- adj_q(X,Y1,Y3), !adj_q(X,_,Y1), all_adj_received(X).
    
     persist[foo].
     foo(X,Y)@next <- !foo(X,_), bar(X,Y).
     bar(X,Y) <- adj_dq(X,Y, _).

Basically the gist of this example is that the committed choice is operating on the FD Foo.1->Foo.2, and we're sorting so that for every Foo.1, the Foo.2s come out in timestamp order.  Again, is "T->F Deterministic" sufficient to describe "bar"?

### "committed choice over complete set"

"bar(X,Y)" is F->T->F; "!foo(X,Y)" is T->F


     baz(X,Y)@async <- bar_edb(X,Y).
     count_baz(X,count<Y>) <- baz(X,Y).
     count_bar(X,count<Y>) <- bar_edb(X,Y).
     all_baz_received(X) <- count_baz(X,C), count_bar(X,C).
    
     persist[foo].
     foo(X,Y)@next <- !foo(X,_), bar(X,Y).
     bar(X,Y) <- baz(X,Y), all_baz_received(X).

Again, the gist of this example is that the committed choice is operating on the FD Foo.1->Foo.2, and we're accumulating so that for every Foo.1, the Foo.2s all come out in the same timestep.
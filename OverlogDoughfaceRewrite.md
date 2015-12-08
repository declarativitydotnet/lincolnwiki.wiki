<!-- Name: OverlogDoughfaceRewrite -->
<!-- Version: 2 -->
<!-- Last-Modified: 2009/08/04 19:09:10 -->
<!-- Author: palvaro -->
# Overlog to doughface rewrite examples

## Paths

### Overlog


    define(link, keys(0, 1), {String, String});
    define(path, keys(0, 1), {String, String});
    
    path(F, T) :-    
        link(F, T);
    
    path(F, T) :-
        path(F, I),
        link(I, T);

### Doughface

    1.
    ri_path(F, T)@N :-
        e_path(F, T)@N;
    
    2.
    i_path(A, B) :- 
        ri_path(A, B),
        choose((A,B), ());
    
    // rules 3+5 is redundant with basic set semantics in this case; could omit 3.
    
    pk_path(A, B) :- ri_n(A, B);
    
    4.
    co_path(A, B)@N+1 :-
        i_path(A, B)@N,
        notin del_path(A, B)@N;
    
    5.
    i_path(A, B)@N :-
        co_path(A, B)@N,
        notin pk_path(A, B)@N;

== Heartbeats == 

### Overlog


    define(hb, {String, String});
    define(hb_cache, keys(0,1), {String, String, Long});
    hb_cache(Me, Him, Ts) :-
        hb(Me, Him),
        Ts := time();

intent: store the most recent heartbeat.
intended semantics: replace old values of Ts in hb_cache for the same (Me, Him) with new.  if there are multiple heartbeats in a single fixpoint that acquire different values for Ts, some arbitrary one should be chosen for each (Me, Him).  our rewrite captures all this:

### Doughface


    1 (hb).
    ri_hb(Me, Him)@N :_
        e_hb(Me, Him)@N;
    
    2 (hb).
    i_hb(Me, Him)@N :-
        ri_hb(Me, Him)@N;
    
    1 (hb_cache).
    ri_hb_cache(Me, Him, Ts)@N :-
        e_hb_cache(Me, Him, Ts)@N;
    
    2. 
    i_hb_cache(Me, Him, Ts)@N :-
        ri_hb_cache(Me, Him, Ts)@N,
        choose((Me, Him), (Ts))@N;
    
    3. 
    pk_hb_cache(Me, Him)@N :-
        i_hb_cache(Me, Him)@N;
    
    4.
    co_hb_cache(Me, Him, Ts)@N+1 :-
        i_hb_cache(Me, Him, Ts)@N,
        notin del_hb_cache(Me, Him, Ts);
    
    5. 
    i_hb_cache(Me, Him, Ts)@N :-
        co_hb_cache(Me, Him, Ts),
        notin pk_hb_cache(Me, Him);

And the rewritten program:

    ri_hb_cache(Me, Him, Ts)@N :-
        i_hb(Me, Him)@N,
        Ts := time();


Suppose we have this input trace:

    hb("foo", "foo", 1234)@121;
    hb("foo", "bar", 1234)@123;
    hb("foo", "bar", 1241)@127;
    hb("foo", "bar", 1246)@127;

Our execution will look like:

    e_hb(foo, foo, 1234)@121;
    
    ri_hb(foo, foo, 1234)@121;
    i_hb(foo, foo, 1234)@121;
    ri_hb_cache(foo, foo, 1234)@121;
    i_hb_cache(foo, foo, 1234)@121;
    pk_hb_cache(foo, foo)@121;
    ||
    co_hb_cache(foo, foo, 1234)@122;
    i_hb_cache(foo, foo, 1234)@122;
    ||
    co_hb_cache(foo, foo, 1234)@123;
    e_hb(foo, bar, 1234)@123;
    
    i_hb_cache(foo, foo, 1234)@123;
    ri_hb(foo, bar, 1234)@123;
    i_hb(foo, bar, 1234)@123;
    ri_hb_cache(foo, bar, 1234)@123;
    i_hb_cache(foo, bar, 1234)@123;
    pk_hb_cache(foo, foo)@123;
    pk_hb_cache(foo, bar)@123;
    ||
    co_hb_cache(foo, foo, 1234)@124;
    co_hb_cache(foo, bar, 1234)@124;
    i_hb_cache(foo, foo, 1234)@124;
    i_hb_cache(foo, bar, 1234)@124;
    ||
    ||
    co_hb_cache(foo, foo, 1234)@127;
    co_hb_cache(foo, bar, 1234)@127;
    e_hb(foo, bar, 1241)@127;
    e_hb(foo, bar, 1246)@127;
    
    i_hb_cache(foo, foo, 1234)@127;
    ri_hb(foo, bar, 1241)@127;
    ri_hb(foo, bar, 1246)@127;
    i_hb(foo, bar, 1241)@127;
    i_hb(foo, bar, 1246)@127;
    ri_hb_cache(foo, bar, 1241)@127;
    ri_hb_cache(foo, bar, 1246)@127;
    // some arbitrary one from the current TS.  _not_ the one from 1234.
    i_hb_cache(foo, bar, 1241)@127;
    pk_hb_cache(foo, foo)@127;
    pk_hb_cache(foo, bar)@127;
    ||
    co_hb_cache(foo, foo, 1234)@128;
    co_hb_cache(foo, bar, 1241)@128;
    i_hb_cache(foo, foo, 1234)@128;
    i_hb_cache(foo, bar, 1234)@128;
<!-- Name: OverlogEventExample -->
<!-- Version: 2 -->
<!-- Last-Modified: 2009/07/24 07:32:15 -->
<!-- Author: palvaro -->
In the program below, i() and w() are true only once, because i() is never reevaluated.  To make i() behave like a real IDB, we'd need to hint it to evaluate every timestep, via a logical clock with a step of 1.


    program matter;
    
    define(p, keys(0,1), {String, String});
    define(q, keys(0,1), {String, String});
    
    p("host1", "a");
    p("host1", "b");
    p("host1", "c");
    
    q("host1", "c");
    q("host1", "d");
    q("host1", "e");
    
    
    define(i, {String});
    
    i(X) :-
        p(H, X),
        q(H, X);
    
    watch(i, ae);
    
    
    timer(t, physical, 2000, infinity, 0);
    define(w, {String});
    
    w(X) :-
        i(X),
        t();
    
    watch(w, ae);
    
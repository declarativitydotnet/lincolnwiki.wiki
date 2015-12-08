<!-- Name: DoughFaceRewriteExample -->
<!-- Version: 1 -->
<!-- Last-Modified: 2009/08/04 16:35:34 -->
<!-- Author: palvaro -->
## Doughface -> Datalog Rewrite Example

Doughface program:

    link(From, To)@N+1 :-
        link(From, To)@N,
        notin del_link(From, To)@N;
    
    path(From, To)@N :-
        link(From, To)@N;
    
    path(From, To)@N :-
        link(From, Intermediate)@N,
        path(Intermediate, To)@N;
    
    
    link(host1, host2)@123;
    link(host2, host3)@123;
    link(host2, host4)@456;
    del_link(host1, host3)@789;


Rewritten Datalog program (with INFINITY = 1000):

    link(From, To, S) :-
        link(From, To, N),
        notin del_link(From, To, N),
        succ(N, S);
    
    path(From, To, N) :-
        link(From, To, N);
    
    path(From, To, N) :-
        link(From, Intermediate, N),
        path(Intermediate, To, N);
    
    
    link(host1, host2, 123);
    link(host2, host3, 123);
    link(host2, host4, 456);
    del_link(host2, host3, 789);
    
    succ(0, 1);
    succ(1, 2);
    ...
    succ(999, 1000);
    succ(-1, -1);
Like facts, we can express queries against the instantaneous interpretation using constant values for N:

    link(?, ?, 100);
    -----------
    ()
    
    link(?, ?, 127);
    -----------
    link(host1, host2, 127)
    link(host2, host3, 127)
    
    path(?, ?, 127)
    -----------
    path(host1, host2, 127)
    path(host2, host3, 127)
    path(host1, host3, 127)
    
    
    path(?, ?, 888);
    -----------
    path(host1, host2, 888)
    path(host2, host4, 888)
    path(host1, host4, 888)

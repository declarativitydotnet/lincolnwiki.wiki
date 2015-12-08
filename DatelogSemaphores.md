<!-- Name: DatelogSemaphores -->
<!-- Version: 2 -->
<!-- Last-Modified: 2009/07/22 18:43:04 -->
<!-- Author: palvaro -->
what about... semaphores?  let's begin by assuming the existence of an aggregate function choose<> that arbitrarily selects a single element from a set.  we can model choose<> with a more complicated set of rules involving timestamps and min<> (this is also a fairer implementation), at the cost of spilling some ink.

SCHEMA: 

||sem(X)||the semaphore; its integer value||
||want_p(User)||express an interest in the semaphore||
|| p(User)||the want_p succeeded.  just an event, but User holds the semaphore till they insert a row into v()||
||v(User)||release the semaphore||


    // could wait a long time; the queue must be persisted.
    want_p(User)@N+1 :-
        want_p(User)@N,
        notin del_want_p(User)@N;
    
    // could use min<>...
    p(choose<User>)@N :-
        sem(X)@N,
        want_p(User)@N,
        X > 0;
    
    sem(X-1)@N+1 :-
        sem(X)@N,
        p(User)@N;
    
    del_want_p(User)@N :-
        p(User)@N;
     
    sem(X+1)@N+1 :-
        sem(X)@N,
        v(User)@N;
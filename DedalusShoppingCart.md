<!-- Name: DedalusShoppingCart -->
<!-- Version: 20 -->
<!-- Last-Modified: 2010/06/28 02:38:51 -->
<!-- Author: palvaro -->
# Shopping Carts

Shopping carts intuitively appear to be a slightly more complex example of the general ledger pattern.  Instead of reasoning at the storage level in terms of reads and writes and their eventual consistency, we can reason at the application level about what messages or operations commute, are idempotent, etc.

== Local Server Implementation == 


    persist[cart_action, 7, _];
    
    action_cnt(Location, User, Session, Item, Type, count<ReqId>) :-
        cart_action(Location, Client, User, Session, Item, Type, ReqId),
        checkout(Location, Client, User, Session);
    
    // action_cnt and status are not monotonic. 
    status(L, User, Session, Item, Cnt) :-
        action_cnt(L, User, Session, Item, "Add", Cnt),
        notin action_cnt(L, User, Session, Item, "Del", _);
    
    status(L, User, Session, Item, Acnt - Dcnt) :-
        action_cnt(L, User, Session, Item, "Add", Acnt),
        action_cnt(L, User, Session, Item, "Del", Dcnt);
    
    publish(#Client, User, Session, Item, Amt)@async :-
        status(#Location, User, Session, Item, Amt),
        checkout(#Location, Client, User, Session);
    

Above is the original shopping cart prototype, "broken" insofar as checkout is non-idempotent: a second _checkout_ message will result in a second publication.  Persisting _checkout_ as we initially discussed is NOT an option, as this establishes a double-pipelined join between _cart_action_ and _checkout_ -- now _checkout_ tuples are idempotent, but late _cart_action_ tuples will cause us to publish again.  It would appear that we could solve the problem by interposing a persistent table in between status and publish.  But this is not sufficient: we need somehow to enforce the FD that {User, Session, Item} -> Cnt and commit to our first choice.


Below is a version that implements idempotence in a pretty intuitive way: do something if you haven't already done it.  This program is temporally stratifiable -- it needs to spend time to seal fate, and it does this by deferring the visibility of the _log_ tuple.


    <<< publish(#Client, User, Session, Item, Amt)@async :-
    <<<    status(#Location, User, Session, Item, Amt),
    <<<     checkout(#Location, Client, User, Session);
    
    >>> // but log is monotonic, in spite of the fact that it's defined in terms of its own transitive negation!
    >>> // it permanently persists the first cnt for a given {L, U, S, I}, and hence enforces the FD.
    >>> persist(log, 5];
    >>> log_event(L, User, Session, Item, Cnt) :- 
    >>>     status(L, User, Session, Item, Cnt),
    >>>     notin log(L, User, Session, Item, _);
    
    >>> log(L, U, S, I, C)@next :- log_event(L, U, S, I, C);
    
    >>> publish(#Client, User, Session, Item, Amt)@async :-
    >>>     log_event(#Location, User, Session, Item, Amt),
    >>>    checkout(#Location, Client, User, Session);


## Distributed Server Implementation

Because insertions into _cart_action_ are commutative and idempotent by virtue of its being a persisted relation, such insertions have an _eventually consistent_ semantics.  Trivial replication is sufficient:


    // trivial replication
    cart_action(#R, U, S, I, T, Ri)@async :-
        cart_action(#L, U, S, I, T, Ri),
        replicas(#L, U, S, R);

The _checkout_ tuples are a different matter, however.  If we can make the assumption that checkout tuples are sent to exactly one server, the above code is correct.  Otherwise, we either need log coordination among all replicas (2PC, paxos etc), or state at the client that follows a similar idempotence pattern:

## Client


    persist[client_log, 5, _];
    client_log@next(Client, User, Session, Item, Cnt) :-
        publish(Client, User, Session, Item, Cnt),
        notin client_log(Client, User, Session, Item,_);

To complete the program, the rules that send the _cart_action_ and _checkout_ tuples that drive the server code:


    sequence[s, cart_action_stage, 6];
    cart_action_stage(#Server, Client, User, Session, Item, Type, ReqId) :-
        action(#Client, User, Session, Type, ReqId),
        replicas(#Client, User, Session, Server);
        s(ReqId);
    
    cart_action(#L, U, S, I, T, R)@async :- cart_action_stage(L, #C, U, S, I, T, R);
    
    checkout(#Server, Client, User, Session) :-
        checkout_req(#Client, User, Session),
        replicas(#Client, User, Session, Server);

## Observations

Good things: 

 1. The primary goal of the exercise was arguing that our language makes it easy to see that the _cart_action_ tuples have properties (commutativity, idempotence) that make the program state that is dependent upon communication eventually consistent.  This is easy to argue about _cart_action_.
 2. The idempotence logic _makes sense_; it corresponds to our intuition about idempotence (do something if you haven't already done it).  
 3. Pushing idempotence to the client in place of coordination at the servers makes tons of sense; e2e argument, fate sharing etc.

Bad things: 
 1. Regarding (1) above, this example is certainly more clearly evident in the general ledger example [DedalusGeneralLedger here].
 2. We need to rethink the conservative static checks for idempotence to recognize this somewhat obscure implementation.

# Pass 2


    persist[cart_action, 7, _];
    action_cnt(Location, User, Session, Item, Type, count<ReqId>) :-
        cart_action(Location, Client, User, Session, Item, Type, ReqId),
        checkout(Location, Client, User, Session);
    
    // action_cnt and status are not monotonic. 
    status(L, User, Session, Item, Cnt) :-
        action_cnt(L, User, Session, Item, "Add", Cnt),
        notin action_cnt(L, User, Session, Item, "Del", _);
    
    status(L, User, Session, Item, Acnt - Dcnt) :-
        action_cnt(L, User, Session, Item, "Add", Acnt),
        action_cnt(L, User, Session, Item, "Del", Dcnt);
    
    commitfirst[log, 5, 4];
    log(L, User, Session, Item, Cnt) :- status(L, User, Session, Item, Cnt);
    
    // log_event will happen exactly once, for the first 4 cols of log
    publish(#Client, User, Session, Item, Amt)@async :-
        log_event(#Location, User, Session, Item, Amt),
        checkout(#Location, Client, User, Session);
    
    // broadcast the eventually consistent cart_action tuples
    cart_action(#R, U, S, I, T, Ri)@async :-
        cart_action(#L, U, S, I, T, Ri),
        replicas(#L, U, S, R);
    

Client code:


    commitfirst[publish, 5, 4];
    
    sequence[s, cart_action_stage, 6];
    cart_action_stage(#Server, Client, User, Session, Item, Type, ReqId) :-
        action(#Client, User, Session, Type, ReqId),
        best_replica(#Client, User, Session, Server);
        s(ReqId);
    
    cart_action(#L, U, S, I, T, R)@async :- cart_action_stage(L, #C, U, S, I, T, R);
    
    checkout(#Server, Client, User, Session) :-
        checkout_req(#Client, User, Session),
        best_replica(#Client, User, Session, Server);


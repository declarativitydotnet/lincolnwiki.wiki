<!-- Name: DedalusShoppingCartTwo -->
<!-- Version: 2 -->
<!-- Last-Modified: 2010/06/28 03:36:40 -->
<!-- Author: palvaro -->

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
    
    cart_action(#L, U, S, I, T, R)@async :- 
        cart_action_stage(L, #C, U, S, I, T, R);
    
    checkout(#Server, Client, User, Session) :-
        checkout_req(#Client, User, Session),
        best_replica(#Client, User, Session, Server);

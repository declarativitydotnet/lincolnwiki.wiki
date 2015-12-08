<!-- Name: DedalusGeneralLedger -->
<!-- Version: 10 -->
<!-- Last-Modified: 2010/06/24 15:48:41 -->
<!-- Author: palvaro -->
# Single-server

## Server Code

    persist[balance_update, 4, _]; 
    balance(S, C, A, Rid, sum<B>) :-
        balance_update(S, C, Acc, Bal, Id),
        balance_req(S, CAcc, Rid);
    
    persist[balance_log, 4, _];
    balance_event(S, C, Acc, Rid, Bal) :-
        balance(S, C, Acc, Rid, Bal),
        notin balance_log(S, C, Acc, Rid, _);
    
    balance_log(S, C, A, R, B)@next :- balance_event(S, C, A, R, B);
    publish(S, #C, A, R, B)@async :- balance_event(#S, C, A, R, B);

## Client Code


    sequence(id_gen, id_gen_update, 5];
    id_gen_update(Id) :- tbu(_, _, _, _, I);
    id_gen_update(Id) :- tbr(_, _, _, I);
    
    tbu(S, C, A, B, I) :-
        activity(C, A, B),
        best_replica(C, A, S)
        id_gen(I);
    
    tbr(S, C, Acc, Rid)@async :-
        get_bal(C, Acc),
        best_replica(C, Acc, S)
        id_gen(Rid);
    
    
    balance_update(#S, C, A, B, I)@async :- tbu(S, #C, A, B, I);
    balance_req(#S, C, A, R)@async :- tbr(S, #C, A, R);
    
    // hand-wavy part: tbu and tbr are persisted, and we retry (hence our concern about idempotence).  
    // in this model, we assume successor is a complete function: _eventually_ tuples are received.

# Distributed Server

## Server code


    balance_update(#Peer, C, Acc, Bal, Id) :-
        balance_update(#S, C, Acc, Bal, Id),
        replica(#S, Acc, Peer);

## Client code


    client_log_event(S, C, A, R, B) :-
        publish(S, C, A, R, B),
        notin client_log(C, A, R, _);
    
    persist[client_log, 4, _];
    client_log(C, A, R, B)@next :- client_log_event(_, C, A, R, B);

## Walkthrough

### Server Code

_balance_update_ tuples are persisted: this is the basis of our argument that the operation of receiving such tuples is both commutative and idempotent.  The aggregate _balance_ is only computed when there is a request to read the balance.  A _balance_event_ tuple is generated only if a tuple does not already exist in _balance_log_ with the same values for the S, C, Acc, Rid columns: thus we enforce the functional dependency that these columns determine the others.  Changes to the persistent table _balance_log_ are visible only in the next timestep, making the program temporally stratifiable, and the asynchronous effect of _publish_ occurs only when a _balance_event_ tuple is generated: that is, exactly once.

### Client Code

We declare a sequence called _id_gen_ that we use to uniquely identify requests, so that we (or the channel) can retransmit them freely to an idempotent receiver.  We increment the sequence whenever we generate an outgoing message of either type, update or request.  

### Distributed Server

This is simplicity itself, because of the nice distributed properties of the program wrt _balance_update_ tuples.  The bottom line is that the _balance_update_ relation is _eventually consistent_ on all replicas, but since a _balance_req_ tuple may come at any time, one is sure to come before _eventually_.  So while processing of a _balance_req_ tuple is idempotent on any one replica, two replicas might have different answers if sent the same _balance_req_ tuple.  We cannot hope for a better result without coordination.

### Distributed Client

Again, this is an example of ensuring idempotence of processing incoming tuples by using a particular technique for functional dependency enforcement that is made very easy in dedalus: first wins.  The Client, Account and Request identifier should, once a log entry is made and forever after, functionally determine the Balance and the reporting Server.  This resolves any problems described in the previous section.

## Arguments

 1. Commutativity and idempotence of _balance_update_ tuples follow directly from the fact that _balance_update_ is persisted as a set.  Set-add is commutative and idempotent.
 2. Idempotence of _balance_req_ does not follow as easily.  We need to show that the first assignment of a balance (the functionally determined column) to a {C, A, R} (the functionally determining columns) seals the fate of the aggregate, via the temporal, negated self-dependency.

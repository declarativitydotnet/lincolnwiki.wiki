<!-- Name: MaxPlanck -->
<!-- Version: 4 -->
<!-- Last-Modified: 2009/07/21 05:26:08 -->
<!-- Author: palvaro -->
# Examples from the [Max Planck paper](http://www.mpi-sws.org/~rybal/papers/padl09-opeartional-semantics-for-declarative-networking.pdf)
## Event creation vs. eﬀect

    materialize(neighbor, keys(1,2)). 
    materialize(sequence, keys(1)). 
    refresh(@X) :- 
        periodic(@X, E, 3). 
    
    sequence(@X, NewSeq) :- 
        refresh(@X), 
        sequence(@X, CurSeq), 
        NewSeq := CurSeq + 1. 
    
    send_updates(@X) :- 
        refresh(@X). 
    
    update(@Y, X, S) :- 
        send_updates(@X), neighbor(@X, Y), 
        sequence(@X, S). 

and their text:


    
    First, we consider the program given in Figure 1. It 
    consists of the rules presented in the previous section. As described above, every 
    time that a refresh event is generated the node’s sequence number is incremented 
    and a send updates event tuple is generated. Then, the update event will forward 
    the current sequence number to all neighbor nodes. Though, at this point we 
    need to decide what should be the value of the current sequence number. Should 
    it be the value before or after executing the increment?


In Datelog we can choose the behavior we want:


    neighbor(X, Y)@N+1 :-
        neighbor(X, Y)@N;
    
    sequence(X, Curr)@N+1 :-
        sequence(X, Curr)@N,
        notin del_sequence(X, Curr)@N;
    
    sequence(@X, NewSeq)@N+1 :-
        refresh(@X)@N,
        sequence(@X, CurrSeq)@N,
        NewSeq := CurrSeq + 1;
    
    del_sequence(X, Curr)@N :-
        sequence(X, Curr)@N,
        refresh(X)@N;
    
    // don't understand the need for this rule anyhow...
    send_updates(@X)@N :- 
        refresh(@X)@N;
    
    update(@Y, X, S)@N+M :-
        send_updates(@X)@N,
        neighbor(@X, Y)@N,
        sequence(@X, S)@N;

it's easy to see that the update message will carry the previous value of the sequence.  if we wish, it is easy to modify this behavior.


## Internal vs. external events

    materialize(neighbor, keys(1,2)). 
    materialize(store, keys(1,2)). 
    materialize(sequence, keys(1)). 
    neighbor(@X, "node1"). 
    neighbor(@X, "node2"). 
    neighbor(@X, "node3"). 
    store(@X, 1). 
    store(@X, 2). 
    ... 
    store(@X, 10). 
    sequence(@X, 0). 
    sequence(@X, New) :- ping(@X), sequence(@X, Old), 
    New := Old + 1. 
    ping(@Y) :- broadcast(@X), neighbor(@X, Y), store(@X, _). 
    broadcast(@X) :- periodic(@X, E, 5, 1), X = "node1". 

this problem is harder...
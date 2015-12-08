<!-- Name: DatelogHeartbeats -->
<!-- Version: 1 -->
<!-- Last-Modified: 2009/07/21 03:21:28 -->
<!-- Author: palvaro -->
# real-timestamped tuple and other capturing of sideeffects

## in Overlog

    hb_cache(Me, Node, Tstamp) :-
        hb(Me, Node),
        Tstamp := time();
    
    delete
    hb_cache(Me, Node, Tstamp) :-
        hb_cache(Me, Node, Tstamp),
        duty_cycle_timer(),
        time() - Tstamp > 5000L;

## in Datelog

    hb_cache(Me, Node, Tstamp)@N :-
        hb(Me, Node)@N,
        Tstamp := time();
    
    hb_cache(Me, Node, Tstamp)@N+1 :-
        hb_cache(Me, Node, Tstamp)@N,
        notin del_hb_cache(Me, Node, Tstamp)@N;
    
    del_hb_cache(Me, Node, Tstamp)@N :-
        hb_cache(Me, Node, Tstamp)@N, 
        duty_cycle_timer()@N,
        time() - Tstamp > 5000L;


a view over hb_cache, though:

    really_recent(Me, Node, Tstamp)@N :-
        hb_cache(Me, Node, Tstamp)@N,
        time - Tstamp < 1000L;
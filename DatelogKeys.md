<!-- Name: DatelogKeys -->
<!-- Version: 5 -->
<!-- Last-Modified: 2009/07/21 05:59:15 -->
<!-- Author: palvaro -->

## in Datalog:


    define(hb_cache, keys(0,1), {String, String, Long});
    hb_cache(Me, Node, Tstamp) :-
        hb(Me, Node, Tstamp);
## in Datelog:

    hb_cache(Me, Node, Tstamp)@N :-
        hb(Me, Node, Tstamp)@;
    
    hb_cache(Me, Node, Tstamp)@N+1 :-
        hb_cache(Me, Node, Tstamp)@N,
        notin del_hb_cache(Me, Node, Tstamp)@N;
    
    del_hb_cache(Me, Node, Tstamp)@N :-
        hb_cache(Me, Node, Tstamp)@N, 
        hb(Me, Node, NewTstamp)@N,
        NewTstamp > Tstamp;


hb_cache @456
||host1||host2||123||
||host1||host3||124||
------
hb_cache @457
||host1||host2||123||
||host1||host3||124||
------
hb @458
||host1||host2||234||
||host1||host2||235||

hb_cache @458
||host1||host2||123||
||host1||host3||124||
||host1||host2||234||
||host1||host2||235||

del_hb_cache @458
||host1||host2||123||
||host1||host2||234||
-----

hb_cache @459
||host1||host2||234||
||host1||host3||124||



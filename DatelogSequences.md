<!-- Name: DatelogSequences -->
<!-- Version: 5 -->
<!-- Last-Modified: 2009/07/23 01:20:59 -->
<!-- Author: palvaro -->
# Sequences

## in Datalog:

    define(seq, keys(0), {String, Integer});
    seq(host1, 0);
    
    seq(Me, Id + 1) :-    
        seq(Me, Id),
        event(Me);

## in Datelog:

    seq(host1, 0)@0;
    
    seq(Me, Id + 1)@N+1 :-
        seq(Me, Id)@N,
        event(Me)@N;
    
    // this temporal rule alone won't do to sustain seq(), since event() is rarely true.
    
    seq(Me, Id)@N+1 :-
        seq(Me, Id)@N,
        notin event(Me)@N;

i.e., sequence values persist, either with the same id, or with the successor id.  no need to model as an update at all...


but, stray events 


    seq(host1, 27);

would cause weird behavior.
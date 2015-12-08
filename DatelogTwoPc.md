<!-- Name: DatelogTwoPc -->
<!-- Version: 2 -->
<!-- Last-Modified: 2009/07/21 05:44:50 -->
<!-- Author: palvaro -->
# 2PC from netdb paper

## in Overlog

    peer_cnt(@Commander, count<Peer>) :-
      peers(@Commander, Peer);
    
    yes_cnt(@Commander, Xact, count<Peer>) :-
      vote(@Commander, Xact, Peer, Vote),
      Vote == "yes";
    
    /* Prepare => Commit if unanimous */
    transaction(@Commander, Xact, "commit") :-
      peer_cnt(@Commander, NumPeers),
      yes_cnt(@Commander, Xact, NumYes),
      transaction(@Commander, Xact, State),
      NumPeers == NumYes, State == "prepare";
    
    /* Prepare => Abort if any "no" votes */
    transaction(@Commander, Xact, "abort") :-
      vote(@Commander, Xact, _, Vote),
      transaction(@Commander, Xact, State),
      Vote == "no", State == "prepare";
    
    /* All peers know transaction state */
    transaction(@Peer, Xact, State) :-
      peers(@Commander, Peer),
      transaction(@Commander, Xact, State);

== in Datelog == 

    //(peers is materialized)
    peers(@Commander, Peer)@N+1 :-
        peers(@Commander, Peer)@N;
    
    // we could materialize peer_cnt, but it's cheap to compute
    peer_cnt(@Commander, count<Peer>)@N :-
      peers(@Commander, Peer)@N;
    
    // we need to talk explicitly about whether we're materializing vote, and carrying out deductions over it, or 
    // treating it as an event, and naively counting.  we can 
    
    vote(Commander, Xact, Peer, Vote)@N+1 :-
        vote(Commander, Xact, Peer, Vote)@N,
        notin del_vote(Commander, Xact, Peer, Vote)@N;
    
    yes_cnt(@Commander, Xact, count<Peer>)@N :-
      vote(@Commander, Xact, Peer, Vote)@N,
      Vote == "yes";
    
    /* Prepare => Commit if unanimous */
    transaction(@Commander, Xact, "commit")@N+1 :-
      peer_cnt(@Commander, NumPeers)@N,
      yes_cnt(@Commander, Xact, NumYes)@N,
      transaction(@Commander, Xact, State)@N,
      NumPeers == NumYes, State == "prepare";
    
    /* Prepare => Abort if any "no" votes */
    transaction(@Commander, Xact, "abort")@N+1 :-
      vote(@Commander, Xact, _, Vote)@N,
      transaction(@Commander, Xact, State)@N,
      Vote == "no", State == "prepare";
    
    /* All peers know transaction state */
    transaction(@Peer, Xact, State)@N+M :-
      peers(@Commander, Peer)@N,
      transaction(@Commander, Xact, State)@N;

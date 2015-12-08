<!-- Name: ProgressSoFar -->
<!-- Version: 6 -->
<!-- Last-Modified: 2008/10/29 05:21:40 -->
<!-- Author: palvaro -->
1. 2-Phase Commit:
  A terse toy twopc can be found in the repository: 
  https://trac.declarativity.net/browser/gfs/trunk/olg/2phase.olg

2. Leader election:
  The LeLann-Chang-Roberts leader election algorithm assumes a ring topology.  I had a toy program for this but it appears to have disappeared from the repository.  

3. Detector:
   A module for determining potential consensus participants that works by passively collecting heartbeat messages and applying real time constraints.  This is a very rough first pass.  You get leader election for free on top of a detector module, as the max (min; some monotonic function) id (ip, node id, etc) among an alive group is the leader of the group at that time step.  Because Paxos requires leader election for liveness guarantees, and not for safety, this imperfect solution is sufficient.
  https://trac.declarativity.net/browser/gfs/trunk/olg/alive.olg

4. Paxos: 
   This basic paxos implementation: 
     - is clockless, and hence has no liveness properties.  Dueling proposers or the loss of a proposer or acceptor could cause the program to make no progress.
     - satisfies the safety properties of nontriviality and consistency.
     - passes a single decree only.
  https://trac.declarativity.net/browser/gfs/trunk/olg/paxos.olg

5. Liveness
  Pure paxos is completely asynchronous, but to ensure progress, it must be extended to a partially-synchronous system.  We do this by implementing a separate module that keeps track of the messy business of watching a clock, separating this from the core algorithm whose safety properties are independent of timing.
  https://trac.declarativity.net/browser/gfs/trunk/olg/paxos_client_liveness.olg
  

6. Multipaxos:
  Naive multipaxos creates a state machine that can pass an infinite sequence of decrees by executing an instance (uniquely identified in a total order) of basic paxos for each request.  A message-efficient optimization of this basic idea involves executing phase 1 of the paxos algorithm one time for ALL instances (during the uninterrupted lifetime of a single leader), and simply executing phase 2 for each request. This is a work in progress: 
  https://trac.declarativity.net/browser/gfs/trunk/olg/multipaxos.olg



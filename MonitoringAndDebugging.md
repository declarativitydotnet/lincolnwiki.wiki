<!-- Name: MonitoringAndDebugging -->
<!-- Version: 3 -->
<!-- Last-Modified: 2009/02/11 04:24:03 -->
<!-- Author: palvaro -->
monitoring/debugging can proceed from the simplest to the most complicated approaches proposed in the Singh et al. paper:

 1. query the logs (append-only copies of old state)
  * a naive approach is to add a rule or two to nudge info we care about toward a central location

 2. query the program state
  * well, we can already write queries over the program state. but since it's a distributed system, coordinating a consistent view of the whole system seems tricky.
  * except... it's not.  chandy-lamport snapshots are particularly easy for us because we've table-ized the network buffers.  

 3. debug the program through traces 
  * consistent snapshots are great for detecting stable properties, but sometimes we need to know how we reached a certain state.
  * this is a matter of altering the planning to "tap" the dataflow: we record every time
       1. a tuple enters a dataflow
       2. a tuple exits a dataflow
       3. a tuple is fetched from a stored relation

here's the atul singh sandwich:

 1. implement chandy-lamport snapshots in native overlog.  this is a protocol (the meat of the sandwich, in this case with no native code).
 2. tap dataflows, ensure local invariants (and get causal logging for free)
 3. ultimately, write assertions over the global state expressed in the CL-snapshot.

local policy implies global policy via protocol...?
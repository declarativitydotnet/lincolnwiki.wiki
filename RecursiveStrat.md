<!-- Name: RecursiveStrat -->
<!-- Version: 9 -->
<!-- Last-Modified: 2009/10/18 01:42:57 -->
<!-- Author: palvaro -->
[[Image(selfsim.pdf, 300px)]]

We tend to use the word "fixpoint" rather loosely.  Here are several versions:

 1. When we evaluate a stratified program, we individually evaluate each stratum in increasing order.  Each of these is a fixpoint computation (SFP).
 2. In Datalog, the fixpoint is complete when the final stratum of a stratified program is evaluated.  We'll call this the AFP or append fixpoint.
 3. In Overlog, an AFP may have deduced deletions and network messages.  We must process the transitive consequences of these deletions before we side-effect on (or accept input from) our environment, or the initial events and their consequences are not atomic.  We carry out some number of SFPs in this fashion until no new deletions are deduced.  This is a local fixpoint (LFP), and only now may network messages be sent or input events be admitted.  Here we advance the logical clock.
 4. Any further nesting of fixpoints (e.g. transactions, distributed or otherwise) must involve some protocol (log, network, etc).
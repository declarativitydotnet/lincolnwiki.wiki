<!-- Name: KeyValueComposition -->
<!-- Version: 7 -->
<!-- Last-Modified: 2010/11/14 23:06:46 -->
<!-- Author: palvaro -->

    > pwd
    /Users/peteralvaro/code/bloom/bud/test/cart
    > ruby harness.rb 1 lib/kvs.rb BudKVS
    > preview outp.pdf

[https://trac.declarativity.net/browser/bud/test/cart/lib/kvs.rb]
[[Image(kvs.pdf)]]


OK, a single-site key-value store isn't interesting.  What does the abstract replicated KVS look like?

    > ruby harness.rb 1 lib/kvs.rb ReplicatedKVS
    > preview outp.pdf

[[Image(rkvs.pdf)]]

This picture doesn't look right, because there is no dataflow connecting send_mcast and mcast_done... This is because ReplicatedKVS is underspecified: it uses Multicast but no particular implementation of it.  But we can experiment by mixing in:


    > ruby harness.rb 2 lib/kvs.rb lib/multicast.rb ReplicatedKVS BestEffortMulticast
    > preview outp.pdf
[[Image(bemckvs.pdf)]]


The coordinated version of the KVS mixes in ReliableMulticast, which is built out of reliable delivery and voting.  It is a big one:


    > ruby harness.rb 2 lib/kvs.rb lib/multicast.rb ReplicatedKVS ReliableMulticast
    > preview outp.pdf
[[Image(rmckvs.pdf)]]




<!-- Name: BudCartAnalysis -->
<!-- Version: 4 -->
<!-- Last-Modified: 2010/11/16 19:20:21 -->
<!-- Author: palvaro -->
[source](https://trac.declarativity.net/browser/bud/test/cart/lib/disorderly_cart.rb)


    ruby plotter.rb lib/disorderly_cart.rb DisorderlyCart
[[Image(DC.pdf)]]


hm, the way we wrote this program, input and output are channels, so it's not connected to the source or sink.  But we can complete the program by mixing in the client code:


    ruby plotter.rb lib/disorderly_cart.rb DisorderlyCart CartClient

[[Image(DCCli.pdf)]]

Now let's mix in the replicated disorderly cart:


    ruby plotter.rb lib/disorderly_cart.rb ReplicatedDisorderlyCart CartClient

[[Image(RepKVS.pdf)]]

Oh right, we've added glue to attach ourselves to a multicast implementation, but haven't specified a concrete one.



    ruby plotter.rb lib/disorderly_cart.rb ReplicatedDisorderlyCart CartClient BestEffortMulticast
[[Image(RepKVSBEM.pdf)]]

Then there is overkill: coordinating that which need not be coordinated:


    ruby plotter.rb lib/disorderly_cart.rb ReplicatedDisorderlyCart CartClient ReliableMulticast
[[Image(RepCartRM.pdf)]]

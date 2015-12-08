<!-- Name: BudStaticAnalysis -->
<!-- Version: 20 -->
<!-- Last-Modified: 2010/11/16 05:56:46 -->
<!-- Author: palvaro -->
[BudCartAnalysis Disorderly Carts!]

[BudDestructiveCartAnalysis Destructive Carts!]

# The Basics: Building up the protocols in Bud

### Delivery

[source](https://trac.declarativity.net/browser/bud/test/cart/lib/delivery.rb)


    ruby plotter.rb lib/delivery.rb DeliveryProtocol
[[Image(dp.pdf)]]

The protocol is of course underspecified in the interface spec.  Below are two concrete implementations of DeliveryProtocol:


    ruby plotter.rb lib/delivery.rb BestEffortDelivery
[[Image(bed.2.pdf)]]

[ReliableDelivery](https://trac.declarativity.net/browser/bud/test/cart/lib/reliable_delivery.rb)

    ruby plotter.rb lib/reliable_delivery.rb ReliableDelivery
[[Image(rd.2.pdf)]]



### Multicast

[source](https://trac.declarativity.net/browser/bud/test/cart/lib/multicast.rb)

We start with a completely unspecified protocol.  We know we need a members table...


    ruby plotter.rb lib/multicast.rb MulticastProtocol
[[Image(basic_mc.pdf)]]

We can specify MulticastProtocol further by including DeliveryProtocol: that is, committing to use some implementation of delivery to implement multicast:


    ruby plotter.rb lib/multicast.rb MulticastProtocol DeliveryProtocol
[[Image(mcdp.pdf)]]

Oh, that looks really underspecified.  We just smashed together two dataflows that don't know about each other, without explaining how to glue them together.  the module Multicast supplies this glue:



    ruby plotter.rb lib/multicast.rb MulticastProtocol Multicast
[[Image(mpmc.pdf)]]

Hm, better but still underspecified.  OH right, we need to supply a concrete implementation of a delivery protocol.  Let's try BestEffortDelivery:


    ruby plotter.rb 1 lib/multicast.rb MulticastProtocol Multicast BestEffortDelivery
[[Image(completebemc.pdf)]]


"Reliable" (but async) Multicast

    ruby plotter.rb lib/multicast Multicast ReliableDelivery
[[Image(completerdmc.pdf)]]



[CidrBud original page]

[KeyValueComposition building the kvs variants]

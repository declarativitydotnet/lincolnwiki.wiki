<!-- Name: DedalusFDFirstWins -->
<!-- Version: 6 -->
<!-- Last-Modified: 2010/06/24 15:52:49 -->
<!-- Author: palvaro -->
Consider the problem of a side-effect that we wish to ensure happens only once.  


== Side-effects == 

We can characterize side-effects as 'actions' or events with two problematic properties:

 1. It may not be possible to tell whether or not the action has occurred, due to distribution in time and space.
 2.  Even if we know that it has occurred, we may not be able to take steps to retract it or its consequences, because it is outside the scope of the system (eg, real side-effects like console output, missles etc).

Such events are well modeled by asynchronous rules.  


    r1
    side_effect(X, Y)@async :- action(X, Y);

== At Most Once == 

How can we ensure that _side_effect_ "happens only once" regardless of how many many times _action_ "happens?"  And what does that even mean?  The naive interpretation would be, modeling _side_effect_ as a relation that includes the dedalus timestamp, that in no execution can there exist two tuples with the same attributes with the same values for their attributes, modulo the time suffix, or to put it another way, the tuple attributes minus the time suffix functionally determine the time suffix.  At most once (the intuitive equivalent of idempotence) viewed this way appears to be the dual of persistence.

And perhaps unsurprisingly, the naive solution is (assuming that the above rule is the only rule defining _side_effect_) to make _action_ a persistent relation, and thus guard _side_effect_ with the idempotence of set semantics:


    persist[action, 2, _];

This is consistent with our original, conservative test for idempotence.  If _action_ is persisted and this is the only rule defining _side_effect_, then any input events that may cause _action_ to become true are idempotent with respect to _side_effect_.  

But to be practical, we need to generalize from sets (uniqueness of all attibutes) to FDs among attributes of relations.  For example. if _action_ defines a function from X to Y which could be nondeterministically derived but must remain functional once derived (say X is a commodity and Y is its price, which is fluctuating but which we want to fix from the time that an _action_ tuple appears) , we may "seal its fate" in the following way:


    persist[action_log, 2, _]
    action_log(X, Y)@next :- action_event(X, Y);
    action_event(X, Y) :- action(X, Y), notin action_log(X, _);

See the pattern?  We could even collapse these rules to the slightly less readable:


    persist[action_log, 2, _]
    action_log(X, Y)@next :- action(X, Y), notin action_log(X, _);

## A path to old-fashioned keys?

This fate-sealing approach to FD maintenance is more or less opposite to the built-in policy of P2 and JOL (last write for the key wins).  Can we easily implement that using similar techniques?  Say X -> Y as before, with Overlog semantics:


      some_keyed_rel(X, Y)@next :- some_keyed_rel(X, Y), notin some_keyed_candidate(X, _);
      some_keyed_rel(X, Y) :- some_keyed_candidate(X, Y);
      some_keyed_candidate(X, Y) :- some_candidate(X, Y), choose((X), (Y));

The third rule is still necessary, to ensure that a set of candidates that collectively violate the key is not inserted in a single fixed point.


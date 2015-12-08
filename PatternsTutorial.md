<!-- Name: PatternsTutorial -->
<!-- Version: 22 -->
<!-- Last-Modified: 2009/08/09 00:02:00 -->
<!-- Author: palvaro -->
# Capturing common patterns in distributed computing via concise logical specifications

## Request / response

To understand how Overlog differs from datalog, we want our first program to involve network communication.  Ping-Pong is an obvious choice:


    program pingpong;
    
    define(ping, {String, String});
    define(pong, {String, String});
    watch(pong, a);
    
    pong(A,@B) :- ping(@A,B);

We first define the relation ping, which has two attributes of type String.  Because we did not specify any key() clause, this will be created as an event table (more on this later), and tuples will not be stored except during the discrete moment in logical time that they are true.  Pong has the same definition.  If we get a pong, we want it printed to the screen: we use the watch statement to do this.

The rest is the program.  If we interpret it (ignoring the @s) as a datalog statement, we see that 
 * there is a tuple pong(A,B) if there is a tuple ping(A,B).

with the location specifiers, the implication is stronger:
 * there is a tuple pong(A,B) at B if there is a tuple ping(A,B) at A.

If you install this program and ping it, it will pong you back (provided that you provide your address as the second attribute).  This is not a particularly interesting distributed program: it is the most primitive reaction that we can imagine a program having to a stimulus, and still interacting with the network.  In database terms, it is an unconstrained single table query without aggregation: all pings produce 1 pong.  In order to make the program a little bit more interesting, we'll give the program some state:


    define(universe, keys(0), {String,String});
    universe("tcp:localhost:10001", "tcp:localhost:10002");

and rewrite our reactive program to conditionally pong:


    ponger
    pong(A, @B) :-
        ping(@A, B),
        universe(@A, B);

By hardcoding network addresses into the universe tuple, we've restricted the program in several ways.  Wherever we see a rule refer to universe(A, B), we may consider the predicate true, with A and B bound to these values.  When we see such a tuple referenced in the "ponger" rule with a location specifier on @A, we known that the predicate is only true when there is a tuple A, B at node A: performing substitution, we see that this predicate is onlytrue when there is a tuple universe("tcp:localhost:10001", "tcp:localhost:10002") AT "tcp:localhost:10001".  So if our own address is "tcp:localhost:10001" (we'll show you how to make it so soon), this predicate is true.

 * there is a tuple pong(A,B) at B if there is a tuple ping(A,B) at A, and a tuple universe(A,B) at A, where universe.A == ping.A and universe.B == ping.B.

if you ping this program, it will pong you back, provided that it is running at "tcp:localhost:10001", your ping was addressed to it (this is tautological; if A==A and the rule is evaluated at A, this is necessarily true), and you are located at "tcp:localhost:10002".  This last condition is not necessary for the rule to be true (a less strict condition that B=="tcp:localhost:10002" is all that's required for this), but necessary for the consequence of the rule (the appearance of a new pong() tuple) to occur.  (footnote: If "tcp:localhost:10002" does not exist, the pong() tuple will never materialize, and if it is not bound to by the pinger process, some process at "tcp:localhost:10002" will receive an unsolicited message.)

This program is no longer just a knee-jerk response to a stimulus: for each incoming ping message,  it compares its values against values against some local state.  If the comparison succeeds, the head of the rule becomes true and the pong message is sent.  In database terms, this is a projection over the join between a stream and a materialized table.  It is easy to see that this generalizes to a large class of patterns in networked computing; an http server comes immediately to mind.  


        http_response(@Client, Server, 'OK', URL, Body) :-
             http_request(@Server, Client, 'GET', URL),
             content(@Server, URL, Body);


A rule can compute functions (either from the host language, provided they are not side-effecting, or built-in), so request/response can implement an arbitrary function:


    ponger
    pong(A, @B, D) :-
        ping(@A, B, C),
        universe(@A, B),
        D := C + 1; 

or


    ponger
    pong(A, @B, D) :-
        ping(@A, B C,),
        universe(@A, B),
        D := SomeClass.someStaticFunction(C);

## Timers and Heartbeats


We'll invoke the JOL interpreter and install our program like this:


    java -cp ant-dist/jol.jar jol.core.Runtime -p 10001 ponger.olg 

and... nothing happens.

Who pings the ponger?  The simplest thing we can do is copy this program to a different file (call the first ponger.olg and the second pinger.olg), and replace the rule "ponger" with:


    pinger
    ping(@A, B) :-
        universe(A, @B);

This is another pretty braindead program: it wakes up, sends a ping message, and then does nothing (except print out the pong message, if one exists!).  A more interesting pinger would ping at regular intervals; say every 3 seconds.  To implement such a program, we'll need the assistance of a special predicate that becomes true only at intervals determined by the wall clock:


    timer(tick, physical, 3000, infinity, 0);

The timer rule declares a predicate called click, driven by a physical clock (telling real time, as opposed to a logical clock telling how many fixpoints have elapsed), which becomes true every 3000 milliseconds, forever, starting at the beginning of the program.  There's one more small wrinkle.  In network rules (rules with explicit location specifiers, and more than one specifier, implies that tuples must be moved around the network to evaluate the rule.  We'll call these network rules for lack of a better term), every predicate must have a location specifier.  Our timer predicate tick() does not, so we'll need to create a dummy event predicate that piggybacks the tick event before attaching the event to our network rule:


    define(localized_tick, {String});
    localized_tick(B) :- tick(), universe(A, B);
    
    pinger
    ping(@A, B) :-
        universe(A, @B),
        localized_tick(@B);

Now we can invoke both programs, and get an endless stream of pings and pongs


    java -cp ant-dist/jol.jar jol.core.Runtime -p 10001 ponger.olg &
    java -cp ant-dist/jol.jar jol.core.Runtime -p 10002 pinger.olg &

Two important observations follow from this example.  The first is that this rule is not significantly different from the "ponger" rule: both are joins of a materialized table and a stream.  They differ only in that ponger's stream corresponds to network events, while pinger's corresponds to a local clock interrupt.  This illustrates how concise the language is, but more importantly, it captures the connection between network events and timers as drivers of dataflow programs.  The second observation is that with this example, we have created the template for another common pattern in distributed systems: the heartbeat message, which is exactly a join between a timer and local state that produces a network message.

As a sidenote, if we want to implement a multicast heartbeat, we can simply add additional facts to the pinger program to indicate the multicast group for the heartbeat:


    universe("tcp:localhost:10001", "tcp:localhost:10002");
    universe("tcp:localhost:10003", "tcp:localhost:10002");
    universe("tcp:localhost:10004", "tcp:localhost:10002");

== State and Automata == 

Let's take inventory of what we've got:

 * request/response - respond to a network message by comparing it to some local state, and projecting some function of the combination of input and local state; ie, implement a function. 
 * timers/heartbeats - take some action at regular intervals, sending a message if certain conditions are met.
 * (the full power of datalog.)

We can imagine building a lot with this: http, dns clients, ping, tracert, various DDOS attacks...  But we still haven't given any examples of how we can deal with state changes.  Many network protocols and distributed systems, from link-layer protocols all the way up to complex consensus and group communication systems, are specified in terms of automata.  For a given input action, such an automaton may undergo a state transition internally, and externally may send messages to other automata.  

Modeling automata in Overlog requires a small modification of the basic request/response pattern:


    state("tcp:localhost:10001", 1);
    
    ponger
    pong(A, @B, C) :-
        ping(@A, B),
        universe(@A, B),
        state(@A, C);
    
    transition
    state(@A, C + 1) :-
        ping(@A, B),
        universe(@A, B),
        state(@A, C);
       

It should be obvious at a glance that we've implemented a counting ponger.  When it gets a request, it takes two actions: 1.) return the current value of the counter, and 2.) increment the counter.  What's less obvious is how the rule is evaluated; unlike in the previous examples, there are some funny things going on here, involving both temporal logic and apparent nondeterminism.  If there is a tuple ping(A,B), a tuple universe(A, B), and a tuple state(A, C), where all three tuples agree in the first field, the first two agree in both, and all three tuples are physically located at node A, then the there are two consequences: 1. ) there is a tuple pong(A, B, C) at node B, and 2.) there is a tuple state(A, C + 1) at A.  Because of the key constraint on the first field of state(), the new tuple will replace the old one.  By doing this, we are in essence creating a temporal logic rule; clearly the state() relation in the head of the transition rule is not the SAME state relation in the body; it is some future version of that relation.  We might have written:


    transition
    state'(@A, C + 1) :-
        ping(@A, B),
        universe(@A, B),
        state(@A, C);

and the meaning would be more obvious.  From an evaluation perspective, we need to be sure (and perhaps we feel superstitious) that when we evaluate this rule, we do not consider the new state() tuple created by evaluating it a possible new input for reevaluation: if we did this, we'd count to infinity.  It turns out that because ping is an event table, the counting-to-infinity interpretatio is ruled out  [PatternsTutorialFootnoteOne]

Thinking about the head of the transition rule as referring to a predicate state'() rather than state() is helpful in interpreting the control flow of the program as well, and dispelling any concerns about nondeterminism in execution.  In a datalog program, rules are not evaluated in any particular order because, in pure logic, order doesn't matter.  Each rule specifies the conditions under which a certain derived tuple may exist; if the conditions are met, the tuple exists, irrespective of any other conclusions that may have been drawn from the same ground data.  

This is all very well and good in a datalog program, which is evaluated over a static set of ground facts until there are no more conclusions to be drawn.  But when we introduce the notions of time and communication, from pure logic to asynchronous distributed systems, we feel uncomfortable (understandably) with the idea of rules firing in no particular order.


## Commit and Consensus

A counting ponger is a trivial example of a networked program with state, and is hardly a distributed system.  But we are very close!  Let's combine the multicast idea introduced earlier with the pinger program, and put some brains in the pinger.  Instead of sending out a ping and printing a pong if it receives one, let's have the pinger send a ping to every one of a list of nodes, and await the replies.  If and only if it receives a reply from all of those nodes, it considers the ping a success.   What does this remind us of?


    program pinger;
    
    define(ping, {String, String});
    define(pong, {String, String});
    define(universe, keys(0), {String,String});
    define(memberCnt, keys(0), String, Integer});
    define(pongCnt, keys(0), String, Integer});
    
    
    universe("tcp:localhost:10001", "tcp:localhost:10002");
    universe("tcp:localhost:10003", "tcp:localhost:10002");
    universe("tcp:localhost:10004", "tcp:localhost:10002");
    
    pinger
    ping(@A, B) :-
        universe(A, @B);
    
    
    memberCnt(B, count<A>) :- 
         universe(A, B);
    
    pongCnt(B, count(<A>) :-
         pong(A, B);
    
    done(B) :-
         pongCnt(B, Cnt),
         memberCnt(B, Cnt);
    

This looks like the beginning of the coordinator side of the two-phase commit protocol! 
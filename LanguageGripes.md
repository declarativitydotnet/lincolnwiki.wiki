<!-- Name: LanguageGripes -->
<!-- Version: 5 -->
<!-- Last-Modified: 2008/11/21 19:38:46 -->
<!-- Author: sears -->
# @A vs A

Here are things we know:

 - @a means 'the tuple that contains me must live on the node reachable at the network address that is stored in the variable 'a'.
 - in a rule with no '@' in it, tuples all live in the same failure domain (machine) as the CPU evaluating the rule.

> Actually, I didn't know the 2nd of these ... it's a jol innovation (that we don't have to adopt if we don't like it). -- jmh

Now, consider the following rule:

     foo(@A,B) :- bar(B), peers(A);
For historic reasons, 'bar' and 'peers' refer to global relations (ie: all tuples in all tables with those names in the entire network), instead of the local relations 'bar' and 'peers'.  Of course, this is unimplemented (and unimplementable...), so the behavior in the current system is undefined.

Here are some lemmas about Lincoln that follow from the existence of global relations:

 - Lincoln provides a SPSD (single program, single data) abstraction over unreliable networks
  - yet claims to be scalable(?!?)
> I think it's SPMD over the reachable participants.  The bundle decision rule lets you decide how to reason about who's reachable.
> Also, note that distributed aggregation/negation is very natural, and will require this kind of reasoning from the programmer. -- jmh
>> Execution is SPMD, but global tables give programmers the illusion of SPSD, which is confusing.
>> We definitely need bundle decision rules for distributed aggregation on global tables.  I'm not convinced that we need them if all tables are local; we could schedule a timeout timer alongside each tuple send, then write rules that listen for the timeout events.  (We'd need a way to encapsulate this; perhaps with some syntax that means 'global relation', or maybe 'view'...) -rcs

 - Each local relation corresponds to a global relation nameable by network peers.
  - Therefore, our network protocol implementations cannot encapsulate their state
  - or communicate with parties they don't trust.  

> Interesting.  This should be pretty fixable if we care to do so.  We could use locspecs or tablename scopes to help.  -- JMH
>> Perhaps table scopes could have types.  One type would be 'local', another 'networkFlood', another 'multicastTree', etc,...

 - In order to execute the rule the runtime must enumerate and contact all machines on the network.
  - So, the runtime must have a list of all such machines
> ?? In your example, that list comes from the peers relation.  Unfortunately, without a locspec, this require peers to be replicated to all hosts.  Thats a simple rewrite.  It will be slow though!  I wouldn't encourage that program.
>> Since the peer list is a relation in my example, you can find it by reading the rules.  If we do implicit distributed operations, then where does the peer list live?

>> (The intention of the program is that each host has a local peers table.  Perhaps the host reads it from a configuration file at startup.  If you wanted to scale, you'd have hosts propagate new peers around the network, and/or have them forward readEvents to their peers.  Then you'd have a gnutella implementation...)
  - Membership protocols, replication, and failover are services provided by the runtime (and inexpressible in vanilla overlog)
> again, ??  we are in the process of implementing these in overlog...
>> Yes, but unless there's a special API to hook in new distributed aggregation implementations, those implementations can't provide global relations, so they are second class citizens, right?
>>
>> I haven't seen a program where 'a(X,Y) :- b(X),c(Y),currentTime(T);' means: a is a globally consistent join of partitioned and replicated relations "b" and "c".  'globally consistent' means all tuples that exist right now (T) according to some paxos instance.  (I intentionally omitted "T" from a, b and c; each time currentTime changes, a gets recomputed...).

  - Accessing a tuple from a table either takes infinite time, is best effort, or provides inconsistent results (it is governed by the CAP theorem)
> The decision-procedure on bundles was our attempt to deal with this declaratively.

Here's a proposed revision of the language that fixes all this stuff by removing the concept of a global relation.  The rule:

     foo(@a,b) :- bar(b), peers(a);
would iterate over the local copy of bar(b), peers(a), and send network events to the (ip,port) contained in a.  Here is a (buggy) implementation of a global relation in the proposed syntax:

    
    // application API: 'put, read, readResult'
    // network protocol: 'putEvent, readEvent, readResponse'
    // application state: 'localCopy'
    
    // Replication algorithm:
    
    putEvent(@A,B) :- put(B), peers(A);
    localCopy(B) :- put(B);
    localCopy(B) :- putEvent(_,B);
    
    // Try local read, then broadcast read request
    readEvent(@A,ME,B) :- read(B), peers(A), me(ME), notin localCopy(B);
    
    // client side read implementation
    
    readResult(B) :- localCopy(B);
    readResult(B) :- readResponse(_,B);
    
    localCopy(B) :- readResponse(_,B);  // keep it around for future reference
    
    // server side read implementation
    readResponse(@FROM,B) :- readEvent(_,FROM,B), localCopy(B);
    

Here are some side benefits of the new syntax:
 - it is impossible to throw a catchable exception, except when evaluating a rule head that contains an '@' (proof left to reader)
> you lost me here -- jmh
>> Fair enough. :)  Here's a proposed exception setup.  It's similar to what we discussed a few weeks ago.  (Breaking out of quotes for wiki formatting):

 - All exceptions are seen by message senders.
 - Not receiving a message is a timeout, not an exception.

Now:

 - If there's an @ on the RHS of a rule, we can ignore it when reasoning about errors.  It is just an annotation that means 'we know this tuple came from that host'
 - Rules without @'s are local, so any schema mismatches would have been caught by the compiler.  Other errors, such as out of memory or exceptions from the runtime environment are hard to recover from, so we'll take the java approach, and just crash.
 - Rules with an @ on the LHS are network sends.  The only exceptions they generate are network exceptions, and there only are a few types, such as "localhost is Offline", "TCP/IP connection failed", "Permission denied", "Unexpected tuple", "Schema mismatch", etc...
>> -rcs
 - the meaning of predicates that don't contain '@' is the same, regardless of the surrounding rule.  In the current syntax "tuple(a,b)" could be evaluated locally, or require contacting every host in the network.
> we should settle on a clear interpretation -- jmh

The example program violates the 'don't mix @ and not-@' in 3 out of 8 replication-related rules.  I argue below that 3 more rules should be required to violate the current syntax, leaving two that are legal in the current system.

Here are the results of an informal user study regarding the current syntax (with the @/no @ rule):

 - Peter: Introduce a dummy event table and a dummy rule to satisfy the syntactic requirements regarding @ and not @ tuples.
 - Neil: Insert a dummy column into each table and add location specifier for localhost to each tuple in the table.
 - Rusty:
  - Tried peter's approach, but didn't create a dummy event table, which leads to an infinite loop.
  - Couldn't figure out how to spell 'localhost'.  (Still doesn't know how, and is still confused about the semantics of 'localhost'...)
  - Tried mixing @ and not @ in a rule, which helpfully delivers "event(@B,...)" to the machine that generates the tuple.

Peter's approach is the most elegant, and would significantly increase the size (and decrease readabilty) of the program
> but this should be an easy rewrite under the covers.  I don't see that as a major objection -- jmh
>> Agreed!  Peter's approach currently can force unnecessary materialization of tables, but the new event semantics will fix that. -rcs

If we require the presence of '@' in predicates that process network events (which would add 3 more illegal rules to the example above...), then we can use taint analysis to perform a security audit of an overlog program:

 - '@' in predicates are taint sources
 -  materialized (but not event) tables are taint sinks, as are native method invocations, and heads that contain '@'.
> cool direction to push further on.  Two starting points are the [Eurosys paper](http://p2.berkeley.intel-research.net/papers/EuroSys2006-debugging.pdf) and Boon's SendLog work. -- jmh
>> There might be a transactional isolation story here too. -rcs

Also, we could introduce this syntax:

 `incomingEvent@Source(...);` where 'Source' is generated by the runtime based on the incoming socket's ip:port pair (or an SSL certificate if we really care about security; we could even implement capabilities if we want to get fancy).

this would let programs verify the source of their messages, so that each peer could be granted a different set of permissions.

> My general take here is that we can choose either to default to "partition by localhost" or "global relation".  Both of those can be implemented via rewrites down to fully-localized Overlog, so this is really a question of managing programmer expectations, rather than expressivity.  -- jmh
>> It's largely a matter of expectations / program readability.  I'm a bit concerned that defaulting to 'global relation' couples us to a particular model for writing distributed programs, or at least encourages programmers to treat network and local operations interchangeably, even when they shouldn't.  It's not a great analogy, but remote procedure call systems blur local and remote operations, and are notorious for problems with error handling, and for encouraging horrendously bad (needlessly inefficient and complicated) network protocols.
> As with all Overlog, contents of the DB in a timestep depend on liveness, and bundles contain decision rules to cut off waiting.  If that's too simplistic, please argue why!  -- jmh
>> I guess I'm arguing that it complicates the system more than we need to.

>> From what I can tell, there is no concept of waiting built into the current runtime.  We have interrupts on network and timer events, but those are not the same as saying "try to do this for 5 seconds".  Also, I think we can already implement decision rules in pure overlog with timer events.

>> I'd like to see a design where vanilla overlog can express anything that can be expressed in a bundle (other than the language binding stuff...), perhaps with a set of rewrites specific to the bundle API.  The main barrier that I see to this right now is the global relation stuff.  Since we don't have APIs for implementing table handlers in overlog, we can't use overlog to express things like network timeouts over things like table scans or aggregations.
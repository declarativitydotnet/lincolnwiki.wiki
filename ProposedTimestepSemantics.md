<!-- Name: ProposedTimestepSemantics -->
<!-- Version: 7 -->
<!-- Last-Modified: 2009/01/22 16:55:05 -->
<!-- Author: sears -->
# Introduction
This is a rewrite of the [LincolnStoredTables proposal] to provide three types of tables/tuples.

This document removes the discussion of some orthoganonal design decisions (such as high-level event primitives, deferred tuples, etc...), and instead talks about language semantics.  This removes any need to decide on language syntax, or even which primitives should be exposed to the programmer.

For simplicity, I'll use the current JOL syntax and language primitives to explain how it would work.  Choosing better syntaxes and the removal of #insert/#delete are unrelated to this proposal.

# Proposed Semantics

In the current system, each timestep has an EDB and and IDB.  The next timestamp's EDB is the union of the last timestamp's EDB and IDB.

In this proposal, the IDB is discarded at each timestep.  As in conventional datalog, the EDB cannot be modified by datalog rules (and therefore, has a derivation / reference count of one).

Datalog programs instead must use external primitives to modify the EDB.  In JOL terms, a program would trigger 'delete' rules or event
triggered rules (ones with explicit #inserts and #deletes) to make changes to the EDB.

In the next timestep, the IDB will be computed from scratch using the new version of the EDB and any incoming events.  Event tuples are
inserted into the IDB at the beginning of each fixpoint. 

This gives us some nice properties that can be statically checked:

 - Programs without #'s or delete rules are just distributed datalog (SPSD), and are equivalent to a local datalog program that can be obtained by removing all the '@' signs.

 - Programs that only contain '@'s in event triggered and delete rules form networks of local datalog programs that communicate via events. (MPMD or SPMD)  The event rules define the interface exposed to the network, simplifying security analysis.

> I take it you are assuming that a predicate with no '@'s is defined to be the contents of the local partition of that table? -- JMH
>> This opens a can of worms that I want to avoid in this discussion.  I think this is just a matter of syntax for datalog predicates (global and local views of a table make sense).  For event-triggered predicates, I think it *has* to be over the local partition.  The intuition I was working off of was that updates by localized datalog rules would be handled declaratively by the runtime.  After thinking about it for a bit, I think this is difficult to do without explicit local vs. global syntax for predicates.   However, it gives us the nice property that datalog location specifiers are hints to the optimizer (modulo side-effecting functions and localized events).  This should let the optimizer choose between some of David's sensor network optimizations.  -- RCS

In either case, the full range of datalog analyses can be applied directly to the overlog program.

 - Programs that only contain event triggered rules are imperative dataflow programs.
> whatever those might be.  MapReduce is an imperative dataflow programming language, but it says nothing about time or state update or all the hard stuff we're wrestling with.  I think this just punts the ball into a separate semantics discussion, and I would encourage us to avoid this. -- JMH
>> If the overlog programmer wants to express time / state update in their program, then these primitives would be useful, especially if we clean up layering of overlog programs down the road.  Even if not, then this is probably a matter of giving programmers more rope to hang themselves with, and I'm always for more rope, assuming it exposes useful primitives.  Also, it might strengthen our PL story, because we can argue that we're providing a hybrid declarative/imperative programming language.  -- RCS

In all three cases, analyses such as reachability and optimizations such as parallelization, partitioning, replication, etc should be
straightforward.
> not sure how to reason about parallelization/partitioning/replication for tables without '@' signs.  That has to be defined. -- JMH
>> Agreed.

Of course, hybrid programs (ones with none of the three properties) are still possible; static analysis tools could probably verify
subsets of such programs.

# Proposed execution strategy

(TODO: prove this gives us the desired semantics)

Instead of discarding the IDB at each timestep, copy it into the next timestep's IDB.  Then, generate deltas due to changes in the EDB due
to external sources, and drop them into the event queue at the beginning of the next timestep.
> This should be equivalent to materialized view maintenance for Datalog, for which there are a couple papers.  Boon tread this ground for us already for monotonic rules in NDLog, can get refs from him.  -- JMH

Rather than inserting events into the IDB, they would be inserted to the EDB, but only live for a single timestep, and only generate
insertion events.  (I think this preserves the semantics described above.)

It's not clear whether deltas to the EDB due to deletes and event triggered rules can be processed immediately.

> More generally, we should finish the rewriting discussion we started on day 2 of the "retreat", and map all this stuff to Datalog and any inter-timestep updates we can't live without. -- JMH
>> I'm not sure there are any special rewrites for this proposal.  I think you just do the standard IDB->EDB rewrite from vanilla datalog, and you're done.  (The syntax would tell you which predicates/heads of imperative rules read/write from the EDB/IDB.)
>> Also, in this proposal, datalog's output is lost after each timestep increment, so I don't think it's possible to use pure datalog rewrites to get the desired effect.  So, some of the rewrites would need to be event triggered and others would explicitly update the EDB.  -- RCS

# How is this different than the current system?

It boils down to the fact that the EDB tuples are not refcounted.  This provides a nice interface to things that exist outside of datalog
world, like time, side effects, deletions, changes to the database over time, and so on.

> Indeed, the notion of refcounting is only there to support materialized view (IDB) maintenance, and is from the literature that Boon dug into (a paper by Ken Ross I think.) -- JMH
>> That's good to hear; though it exposes a problem with my proposal.  If datalog happens to trigger these events in this order: [t#insert(1); t#insert(1); t#delete(1);], then t(1); will not be in the next timestep's edb.  One possibility is to declare that all programs that can do this are ill-formed (since we don't want people to reason about temporal dependencies within timesteps), another is to refcount deltas to the edb, then set the refcount of everything in the edb to '1' at the next timestep.  The third is to have people reason about causality within timesteps, but that constrains the optimizer and leads to 'subtle' programs. -- RCS


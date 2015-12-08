<!-- Name: LincolnStoredTables -->
<!-- Version: 3 -->
<!-- Last-Modified: 2009/01/19 21:39:29 -->
<!-- Author: sears -->
# Deprecated

This has been rewritten in terms of language semantics, which makes the discussion cleaner.  See ProposedTimestepSemantics

# Original proposal


At the end of the meeting, we had the idea that we could extend Boon's
work on soft state a bit.  Here's how it could work.

This doesn't reflect the discussion at the meeting.  Instead, it
reflects some implications of going with one of the proposed designs,
and lists some TODO items that it at least partially addresses (I can't
remember what the other todo's are...).

I think this proposal preserves most of the good features of P2 (equivalence
to datalog) and Overlog (events, etc..), while killing #insert/#delete.


There would be three types of tuples in the system:

 - Event Tuples (Soft State, but without support for timeouts)
 - Datalog (EDB) Tuples (Hard State)
 - Stored Tuples (Tuples in a boon's "log" table; perhaps these could be called
   'imperative' or something...)

Here are constraints that might lead to a sane system:

 - Any rule with an event tuple on the RHS must have a stored tuple on the LHS.
    - Stored tuples are not reference counted.  Deletes are never propagated
      to them.
    - Stored tuple insertions/deletions appear in the next logical clock tick (after the event is consumed).

 - Any rule starting with the 'delete' keyword has a stored tuple on the LHS.
    - Therefore, 'delete' cannot directly remove a reference counted tuple
    - deletes due to a 'delete' rule are propagated.

1) location specifiers (@ vs no @)

If you choose to write your program so that all distributed
rules (w/ different location specifiers in the head and body) have
event tables on the LHS, then their output must be to a stored table.

  - This gives you 'local by default' semantics with no distributed
    datalog joins.  In other words, your program is a network of local
    datalog programs, glued together with imperative dataflow code.

If you choose to write distributed rules w/ datalog tables on the LHS,
then you have a distributed datalog program, and the runtime deals w/
distributed joins, etc...

If your overlog program does not call native methods or contain a
stored table (and, therefore has no rules w/ events in the RHS,
'delete' calls, or side effects), then removing the '@' signs will
produce an equivalent (non-distributed) datalog program.

Of course, hybrids of the three choices are possible...

2) counters

Here is a counter in this language:

    E is an event table.
    D is a datalog table.
    S is a stored table.
    
    S(x,y+1) :- E(x), S(x,y);  // S has keys(0); or we could add a 'delete' rule
    S(x,0)   :- E(x), notin S(x,_);
    D(x,y)   :- S(x,y);

3) defer (all writes to stored tables are deferred)

4) verification (we can rely on logical implication for rules w/ datalog tuples on the lhs)

5) The meaning of [im]mutable / append only / truncation / etc... can be expressed in terms of constraints on 'delete' rules (for immutable/truncation) and on table schemas (append only -> auto-increment field in PK).  Such table constraints make no sense for datalog tables.  This allows us to provide joe's 'flavors' of persistence without regard for semantics (such as reference counting) required for normal datalog derivations.

Let's assume further that programs can register their own (native or
overlog) implementations of stored tables, through a narrow, local
programming API.

  - Distributed tables would reflect the local view of the table
    through the API.

  - Therefore, stored tables could have arbitrary semantics.

  - I think that arbitrary semantics for datalog tables makes things
    difficult to reason about (at least for now), so I'll disallow
    datalog tables with custom implementations.


7) Error handling:

If we prevent programs from joining event tuples to datalog tuples,
then error handling is pretty simple:

If the LHS of a rule is a datalog table, all errors are timeouts.

Otherwise, errors are synchronous, since the rule is triggered by or
generates an event.  This means that it only joins to non-reference
counted local data, or distributed data hidden behind a local
interface, so it's essentially imperative.

(Regardless of the restrictions we choose, I'm not sure how joe's 'all
errors are timeouts' model would mesh w/ events, similarly, my 'all
errors are failed sends' doesn't make sense for distributed datalog
rules).

8) if-then-else (not solved)

Unfortunately, this suffers from the same problem as jol when it comes to if-then-else.  Here is a terrible hack to work around the problem:

 - Rules triggered by the same event tuple are processed in the order they're written in the source file (this would be less bad if the syntax for such rules was different than the syntax for datalog rules).

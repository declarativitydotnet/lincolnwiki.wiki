<!-- Name: DedalusCommuteEscrow -->
<!-- Version: 11 -->
<!-- Last-Modified: 2010/05/25 18:16:33 -->
<!-- Author: palvaro -->
# Proving commutativity of _xact_ tuples in the escrow program


    persist[xact, 4, del_xact];
    
    balance(Account, sum<Amount>) :-
        xact(Account, Amount, _, _);
    
    receipt(Account, Client, Amount, Uniq) :-
        balance(Account, Amount),
        balance_inq(Account, Client, Uniq);

Observe that the following primitive operations are commutative; we'll take these as subset of the axioms we'd be interested in:

 1. set union, and the addition of a single element to a set.
 2. set intersection and selection.
 3. Group-by aggregates over sets (e.g. sum)

Look at the transitive closure of the dependency graph starting with _xact_.  The operations _xact_ participates in are:
 1. Set-add.  Because _xact_ is persistent and no deletions on it are defined, _xact_ tuples can only be added to the set.
 2. Group-by, Sum.  Aggregate operations over a set are always commutative w.r.t. individual members of the set.  However, the sets they define (a singleton for each group) are nonmonotonic; changes to the underlying group will cause a 'replace' operation to be performed on the output 'cell.'  The produced tuples do not readily commute with other tuples (e.g., tuples like _balance_inq_, with which they may join in other rules.

All of these operations commute, and hence the arrival order of _xact_ tuples does not affect the final state of the database.  

## What doesn't commute?

But as a corollary of (2) above, _xact_ tuples do not commute with _balance_inq_ tuples (recall that we've defined commutative of tuples not necessarily in the same relation).  This is easy to see:


    xact(1, 10, h1, 123)@1;
    xact(1, 4, h1, 124)@2;
    xact(1, 3, h1, 125)@3;
    -- balance(1, 17)@3;
    
    xact(1, 10, 126)@4;
    balance_inq(1, h1, 567)@4;
    receipt(1, h1, 27, 567)@4;

Whereas,


    balance_inq(1, h1, 567)@4;
    receipt(1, h1, 17, 567)@4;
    xact(1, 10, 126)@5;

By moving the xact on the other side of the balance_inq tuple, we change the value of receipt.  But this isn't interesting, right?  Of course an aggregate doesn't commute with unions on the set over which it is defined.  To 'solve' this issue, we would need the client to provide enough information to totally order the _xact_ and _balance_inq_ tuples, e.g.:


    balance(Account, Uniq2, sum<Amount>) :-
        xact(Account, Amount, _, Uniq),
        balance_inq(Account, Amount, _, Uniq2),
        Uniq < Uniq2;
    
    receipt(Account, Client, Amount, Uniq) :-
        balance(Account, Uniq, Amount),
        balance_inq(Account, Client, Uniq);

## Notes and Observations

[AcidNotes Notes]

The reasoning above led me to another rule of thumb.  It is in general impossible to use an async-generated table (one that appears in the head of an async rule) to drive a scalar update (e.g., add to a balance tuple, increment a sequence, etc), because we have no control over arrival of async tuples and many tuples may arrive at the same timestep.  If we wish to modify state based on tuple arrival, we _must_ either meter the tuples via a queue or a similar construct that allows us to _see_ only one per timestep, or we must process them as a set (i.e., via an aggregate function).

Clearly we should do the latter if all pairs of tuples commute and the former otherwise.  
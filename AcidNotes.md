<!-- Name: AcidNotes -->
<!-- Version: 1 -->
<!-- Last-Modified: 2010/05/25 17:59:28 -->
<!-- Author: palvaro -->
balance_update is an "event" table.  an important corollary of this is the fact that the "same" event can occur many times.


assume for now a communication medium that delivers messages exactly once.


    balance(User, Balance)@next :-
        balance(User, OldBalance),
        balance_update(User, Update),
        Balance = OldBalance + Update;


of course, we could equivalently say:


    balance(User, Balance)@next :-
        balance(User, OldBalance),
        balance_update(User, Update),
        sum(OldBalance, Update, Balance);

we'd like to be able to prove, or perhaps to discover, that this 'function' is commutative.  since we're only dealing with one rule it's pretty trivial, but let's see how this plays out:


    function balance_update(User, Update) is {
        balance(User, Balance)@next :-
            balance(User, OldBalance),
            balance_update(User, Update),
            sum(OldBalance, Update, Balance);
    } return Balance from sum(OldBalance, Update, Balance);
    
    
    balance_update(peter, 10)@0;
    balance_update(peter, 15)@1;
    balance_update(peter, -3)@2;
    
    balance_update(peter, 10)@1;
    balance_update(peter, 15)@2;
    balance_update(peter, -3)@0;
    
    balance_update(peter, 10)@0;
    balance_update(peter, 15)@0;
    balance_update(peter, -3)@0;

commutativity and associativity essentially tell us that all of these traces are equivalent wrt the final state of the database.  commutativity alone isn't particularly helpful because it only tells us that we can reorder any two operands.  any such update is essentially (ARG + STATE) -- commutativity merely tells us that we could as easily do (STATE + ARG), but it's associativity that tells us that if STATE = (ARGx + ARGy), we can have (ARG + (ARGx + ARGy)) but also ((ARG + ARGx) + ARGy).  state-change of this kind corresponds essentially to an infinite formula, and I am not sure that it's useful to separate the two properties in this analysis.  so from now on let's call it the CA property.

how do we know that the function balance_update has CA?  even for this simple example it's a bit tricky.  the property initiates in the builtin predicate sum(A, B, C), which is exactly addition and is CA by definition.  that is, C: if sum(A, B, C) then sum(B, A, C), and A: if there exists a C s.t. sum(A, B, C) and sum(C, D, E) then there exists an F sum(B, D, F) and sum(F, A, E).  note that we need to refer to two different sum() tuples to state the desired associativity property, which seems difficult to prove wrt our example because sum() only occurs once within the function.  but that's not really true -- it occurs in the head and the body of a rule and hence occurs twice (we know they're not the same tuple b/c of the @next)

so in fact we have:


    balance(U, O)@N
    balance(U, New)@N+1
    balance_update(U, BU)
    sum(O, BU, New)@N (for all N, b/c sum is a pure function)

[...] not sure where I was going with that...

but this program is broken anyway.  consider the execution of the last triplet of facts and an arbitrary balance() atom for the same user.  it will join with all three and project three new facts into the next timestep.   the intent is rather that each change to balance involves the previous value of balance.  this implies serialization of updates...

(a thought.  what if the difficulty is expressing the CA operator as a part of a rule body, rather than as an operator over sets.  eg define a table and say, for this column, resolve duplicates in the other columns by summing, etc)


    function balance_update(User, Update) is {
        buq(User, Update, N) :-
            balance_update(User, Update)@N;
    
        buq(User, Update, M)@next :- 
             buq(User, Update, M), notin del_buq(User, Update, M);
    
        chosen(User, Update, M) :-
            buq(User, Update, M)@N,
            choose((N), (User, Update, M));
    
        del_buq(User, Update, M) :-
            chosen(User, Update, M);
        
        balance(User, Balance)@next :-
            balance(User, OldBalance),
            chosen(User, Update, _),
            sum(OldBalance, Update, Balance);
    } return Balance from sum(OldBalance, Update, Balance);

The unfortunate thing about this setup, of course, it that in order to ensure correct behavior of the function requires that we serialize its inputs.  it's CA, so we shouldn't need to do this; we're losing parallelism that we should be able to hang on to!

because the function is CA, we may not only reorder the enqueued updates any way we like, but we may pre-aggregate them.


    function balance_update(User, Update) is {   
        diff(User, sum<Update>) :-
            balance_update(User, Update);
    
        balance(User, Balance)@next :-
            balance(User, OldBalance),
            diff(User, Update),
            sum(OldBalance, Update, Balance);
    
        
    } return Balance from sum(OldBalance, Update, Balance);

is this functional?  well, we throw away the return value anyway.
is it idempotent?  certainly not.
is it pure?  certainly not.
is it CA?  yes, but how do we know?  balance_update()


------------------------------------

another way of looking at this would be to say that the subprogram balance_update() has a constraint on the relation it updates: it only affects one row per value of User.  another way of saying it: it does an update, no inserts.

finally: is this a real example?  or an optimization of a reality in which the balance_update table is the only fact, and current balance is a single derived aggregate?

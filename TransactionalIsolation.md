<!-- Name: TransactionalIsolation -->
<!-- Version: 1 -->
<!-- Last-Modified: 2008/11/15 07:43:28 -->
<!-- Author: sears -->
# Transactional Isolation

This page contains our current thoughts on transactional isolation.

## The recursive phantom problem

Consider this program:


    a(X) :- b(X);
    b(X) :- c(X);

### txn 1:

    c(Y)                    :- evt(X,Y), notin a(X);
    facts("C(y), not C(x)") :- evt(X,Y), notin a(X);
    evt("x", "y");

### txn 2:

    c("x");

and this schedule.  In the initial database, a(X) does not exist:

|| txn 1                                || txn 2                          ||
|| read  a(X)                           ||                                ||
||                                      || write c(X)                     ||
|| write c(Y)                           ||                                ||
|| write facts("C(Y), not C(X)")        ||                                ||
|| commit                               ||                                ||
||                                      || write b(X)                     ||
||                                      || write a(X)                     ||
||                                      || write facts("C(X), not C(Y)")  ||
||                                      || commit                         ||

Here are the lock sets at txn 1's commit, assuming they're using long read and write locks, and locking phantoms:
|| txn 1  || txn 2  || 
|| S a(X) || X c(X) ||
|| X c(Y) ||        ||
|| X facts("not X,Y") || ||

so, txn 1 commits, and releases all locks.  txn2 is the only other transaction in the system, so it cannot deadlock, and commits.

However, the schedules are not serializable.  Datalog semantics let us infer that !a(X) -> !c(X).  This lets us prove that C("x") and C("y") do not both exist in the database after a serial execution of these two transactions.

General predicate locking would fix the situation.  Forcing txn 2 to honor txn 1's locks until it commits would also work.

The obvious (and perhaps correct) generalization of this would be to have all transactions honor all lock sets of any committed transactions that committed after the current transaction began.  This seems like it might work because datalog will ensure that txn2 will conflicts with txn1's write set before txn2 reaches fixpoint.
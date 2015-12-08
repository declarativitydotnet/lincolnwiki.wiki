<!-- Name: DedalusAssignmentComittedChoice -->
<!-- Version: 14 -->
<!-- Last-Modified: 2010/06/28 16:48:33 -->
<!-- Author: jmh -->
# Nonmonotonic, Inductive Kernels

## The kernels

 1. *Assignment*: Establish or update the value (a subset of columns of a relation) associated with a key (a subset of columns).  Assignment may repeated be performed (in time), changing the values.
 2. *Committed Choice*: Establish the value associated with a key, immutably for all time, at some time.

Assume (inductively) for the following examples that we have the functional dependency:

*condition(A, B) : A -> B*

|| Assignment || Committed Choice || 
|| [[Image(assignment.jpg, 250px)]] || [[Image(committed_choice.jpg, 250px)]] ||

Boiled down to so simple a form, it's easy to see that these (syntactically unstratifiable but) temporally stratifiable constructs are duals.
> What does "dual" mean here, really?  Let's be crisp.  -JMH

## Observations

=== Mutable storage === 

As we defined them in the techreport, these retractable predicates are a generalization of _assignment_ in which 
  1. Instead of a single _condition_ table, both an insertion and a deletion rel are specified (to allow deletion without replacement).
  2. All arguments to the persistent relation are included in the negated subgoal: the "whole" tuple goes when deleted

On the surface, the mutation is this:

    r1 log(A, B)@next :- insert(A, B);
    r2 log(A, B)@next :- log(A, B), notin delete(A, B);

But this spends time that we need not spend.  In some sense, because we are not enforcing a FD over a subset of the columns (the whole tuple is the key), set semantics (dup elimination)  does the work for us.  This further reduced program is near-equivalent:


    r2 log(A, B)@next :- log(A, B), notin delete(A, B);

But it must be semantically significant that the consequence is deferred in the first program and immediate in the second!
> What is immediate in the second program?  I see only one rule, and it's inductive. -- JMH

### "At most once" tables
As we defined them, they are a generalization of _committed choice_ in which an event table is interposed between r1 and _log_:


    r1 log_event(A, B) :- condition(A, B), notin log(A, _);
    r2 log(A, B)@next :- log(A, B);
    r3 log(A, B)@next :- log_event(A, B);

We could have "spent" the time in r1 or r3.  _log_event_ is by definition true exactly once.

It should be easy to convince ourselves that an "at most once" predicate provides a useful construct for creating idempotent logic in a bottom-up manner.
> What's your goal with this statement?  What specific conjecture would you like to convince yourself is true?  -- JMH
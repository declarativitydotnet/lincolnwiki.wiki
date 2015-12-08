<!-- Name: OverlogPositives -->
<!-- Version: 6 -->
<!-- Last-Modified: 2009/09/24 23:16:18 -->
<!-- Author: wrm -->
The following list needs to be populated with examples.  We're focusing here on language elegance, not on optimizability, checkability, or debugging.

 1. asynchronous messaging as joins of streams and state   
   {{{
msg(Client, @Server, X) :- request(@Client, Server, X)
response(@Client, Server, X, Y) :- 
  msg(Client, @Server, X), service(@Server, X, Y).
   }}}
 1. timers as data (a variant of the previous point)
 1. implicit distributed messaging via location specs (e.g. routing  examples, I know you guys didn't use this much in BOOM)
 1. transitive closures on graphs (routing & belief propagation)
 1. dynamic programming (query opt, machine learning algs)
 1. Something spiritual about modularity, along the lines of DRY.
    1. Since this is supposed to be spiritual, it's good to have concrete examples.  Assertions vs. business logic is a classic example.
    1. Maybe also something vauge about encapsulation of logic, aka: application independence (the database way) vs. encapsulation of state (the object oriented way)
 1. Consistency at fixpoint granularity?
    1. Not as powerful as transactions.  Easier to think about?
       1. Semaphores as counters
       1. Deadlock subset of non-stratifiability?
          1. Implies resource ordering subset of local stratifiability
 1. Temporal logic
 1. Impedance mismatches! (Abandon objects)
 1. Partitioning/Scale-Out
 1. Metaprogramming
 1. Good fit to problem domain
 1. Optimizable....
 1. Theorem proing
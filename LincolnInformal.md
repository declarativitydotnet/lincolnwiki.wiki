<!-- Name: LincolnInformal -->
<!-- Version: 11 -->
<!-- Last-Modified: 2009/01/21 05:41:18 -->
<!-- Author: jmh -->

## This Document
This document is an informal first draft of a language specification for Lincoln.  It will hopefully serve to seed both a more formal document, and a more readable tutorial.


''The text below needs work.  It has been left here to allow it to be cannibalized and fixed.  More useful [LincolnInformalNotes notes are here].

## Lincoln Bundles
We begin with a description of a simple Lincoln _bundle_.  A bundle contains four parts: a `definitions` block, a `logic` block, a `reduce` block and an `export` manifest.


    #!ruby
      bundle shortestPaths
        definitions
          table link(@+Source, +Destination, Cost)
          cache path (@+Source, +Destination, +NextHop, Cost): 30sec
          cache minCost(@+Source, +Destination, MinCost): 30sec
        end
    
        # monotonic logic here; could support multiple syntaxes
        logic do datalog
          path(@S,D,D,C) :- link(@S,D,C).
          path(@S,D,B,C1+C2) :- link(@S,B,C1), path(@B,D,C2).
        end
    
        reduce do datalog
          minCost(@S, D, <C>) :- path(@S, D, _, C).
        end
    
        exports path, minCost
      end
The `definitions` block defines the collections used in the rules.  `cache` collections house records that automatically expire (disappear) after a timeout period specified in their definition.  `table` collections have no timeout, and will maintain their records for the full length of an _execution_ (see below for semantics of execution.)   A lifetime of 1 _tick_ corresponds to a stream of instantaneous _event_ objects that expire as soon as they are read _(we won't have defined logical time just yet, so need to work with analogies.)_   Currently all tuples are discarded at the end of an execution -- we will likely introduce persistent tables in future which will maintain tables across executions.  The schema syntax illustrated above uses the `@` sign to specify the location specifier; fields participating in the primary key are prepended with the `+` sign.  Clearly this syntax is open for modification.  _We need to settle on a definition of non-partitioned predicates!_

The `logic` block specifies a set of monotonic rules and extensional facts to be executed to fixpoint.  It supports [NDLog](http://db.cs.berkeley.edu/papers/sigmod06-declar.pdf) -- monotonic, horizontally-partitioned datalog with scalar functions.  It includes recursive rules.  No aggregation or negation is allowed.  For simplicity here we will use NDLog syntax and refer to it as datalog for familiarity.  Very soon we will want some syntactic sugar.

The `reduce` block specifies a set of rules containing aggregation and negation.  Currently no recursion is allowed in a reduce block.  

The `export` manifest names tables that can be named from other bundles.

## Lincoln Execution: Model
A bundle provides declarative specifications of the contents of collections.  They can be thought of as constraints or invariants.  They are not programs, and by themselves have no execution semantics.

Typically, Lincoln is used in concert with an imperative language (we use Ruby here) to execute a set of bundles that may refer to each other's exported collections.  A `raft` is the Lincoln construct for a set of bundles (probably need to pick a better name).  For a raft to be well-defined, its bundles may not have cyclic references to each other.

`Driver`s are host-language objects that provide execution context for Lincoln rafts.  Given a Driver over a raft, any tables exported in the raft's bundles are accessible in a host language as methods of the object whose return type is an Array.  The `Driver` executes the raft's logic lazily -- the first time a _kicker_ method is invoked on the Driver.  Kickers include any methods that enumerate elements of a Driver's tables.  A simple example is given below:

    #!ruby
      r = Raft.new([allPaths])
      d = Driver.new(allPaths)
      
      d.minCost.each do |m|
        puts m
      end
`r` is a raft consisting of one bundle, `allPaths`.  When the `each` loop over `d.minCost` is first reached, all of the bundles in `r` are computed by the Lincoln runtime in a single atomic action, after which their contents are materialized (_frozen_) and will not be recomputed.

_discussion here on ensuring that cache data is correctly expired before execution.  also mention event queues -- how will that work with one-shot queries?_

_section here on distributed rules and the need for barrier decisions.  give intuition with timeout-based barriers, discuss the notion of rafts-as-barriers to be revisited momentarily.  First, an aside on Time._

### Time and Events
_start with discussion of expressing a timeout in Lincoln as the execution of a raft at some wallclock time.  introduce notion of Time As Data (i.e. Events) in a cache with lifetime 1tick.  Talk about an execution semantics that links logical to (local) physical time by ensuring that a Time event is enqueued at an appropriate wallclock time, resulting in kicking the execution of the corresponding Driver.._

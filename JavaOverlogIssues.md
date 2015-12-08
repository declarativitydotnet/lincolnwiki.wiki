<!-- Name: JavaOverlogIssues -->
<!-- Version: 6 -->
<!-- Last-Modified: 2008/12/01 23:30:05 -->
<!-- Author: nrc -->
# Issues in JOL

This page documents feature requests, bugs, and areas for improvement in the JOL code.

## Bugs
 * Runtime#install() should call evaluate() -- otherwise installations aren't scheduled in the order they are inserted, which can produce the wrong results
 * Track down XTC concurrency bug and report it: we shouldn't have to manually synchronize on the XTC "runtime" object in the TypeChecker
 * Get rid of the build dependency on servlet-api.jar
 * Get rid of the build dependency on the entire XTC jar -- right now the JOL jar file is 5MB, the vast majority of which is XTC code we don't actually use
 * System#schedule() should type-check its inputs. That is, we should check that the Java types of the input tuples match the types expected by the Overlog schema. Otherwise the user will see hard-to-diagnose runtime errors.

## Code cleanup
 * Remove redundancy: the table name is specified in both the parameters to System#schedule() and inside the TupleSet itself
  * There is redundancy around the schema specification for a Tuple as well, apparently.
 * Giving certain classes the same name as classes in java.lang is not a great idea: System and Runtime, for example.
 * Generally speaking, we need to take a long look at exception handling -- both inside the JOL implementation itself, and how exceptions/errors of various kinds are propagated into Overlog land

## Possible new features
 * Have a way to access the local port number and hostname from Overlog => add something to the System interface?
  * Having a way to access the Runtime/System instance that is evaluating a given Overlog program would be useful: one method would be accessing stuff from runtime.olg
 * Specifying the schema information from Java is currently awkward. Needing to define the schema in Java is pretty verbose, and separates it from JOL land -- but the alternative (using ordinals directly, etc.) is error-prone. Is this a non-issue in a dynamic language (e.g. Ruby)?
 * Concurrency control: we need a way for a client application to see a consistent snapshot of the database. One trivial way to do this is to serialize the client application and the JOL thread(s) -- but a better solution is probably some kind of concurrency control scheme (either locks or snapshots/MVCC).
 * Continuous query optimization? Need a framework, perhaps -- could implement eddies.
   * Continuous query optimization over the network sounds like a hard problem, but an interesting one.
 * Include file mechanism?
 * The topK/bottomK aggregates could be generalized to allow multiple sorting columns
 * Consider a user-defined type for location specifiers -- right now, we just use a string. Something with more structure might make sense.
 * Pending deletions: currently, we perform the deletions triggered during a fixpoint at the end of the fixpoint. However, it is possible that by performing these deletions, we trigger more events (e.g. change the value of aggregates, trigger on-delete rules, etc.) -- these triggered events are queued for the next fixpoint. This basically makes the fixpoint not represent an atomic unit of computation, which is confusing and probably undesirable. Consider changing?
   * Potential issue: deadlock through deletion?
 * Make the current async evaluation model more general. Instead of always forking an asynchronous thread, provide a synchronous method (e.g. from the driver) to advance to the next fixedpoint. Then either allow the user to call that method in their own thread, or provide a way to spawn a thread to do it async ourselves.
    * Mostly done. Right now, the user needs to synchronize on Driver explicitly -- some sort of "begin transaction" syntax would be cleaner.
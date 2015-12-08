<!-- Name: FriendsAndFamilyTodo -->
<!-- Version: 18 -->
<!-- Last-Modified: 2010/11/07 01:30:18 -->
<!-- Author: nrc -->
# Todo
What do we want to accomplish for the BUD friends-and-family release in early December?

## Documentation
 * Tutorial: walk-through guide to writing a simple distributed program in Bud
    * Quick-start guide or scripts for running on EC2?
 * Language Reference: documentation of all the language features and how they fit together
 * Design Patterns / Programming Style: guidance for _how_ to write idiomatic programs in Bud?
 * Larger Example: build a more sophisticated distributed system using Bud
    * E.g., Zookeeper, Multi-Paxos, GCS, leader election, some flavor of key-value store?
    * E.g., chat/IM program, something more user-facing (Neil)
 * Cleanup examples (Joe/Peter)

## Language Features
 * Nested tuple types
 * One or more collection types for distributed data?
 * Macro system, rewriting, metaprogramming?
 * Conditionals/disjunctions; control logic in general
 * Persistent storage? (Neil)
 * Practical UI concerns:
    * "Terminal" / "console" / "file" / "database table" collection types
      * For file and db, how do we handle external writes?
      * For file, assume append-only
    * Ordered queue -- synchronous / asynchronous?
 * Scalar bindings / assignment inside a rule?
  * Some code there, needs to be fixed
 * Check that join collections are composable
 * Exception handling in the cloud
  * What happens if a Ruby exception is thrown? Ship it to a single location / report it via a Bloom collection stream
 * Classes vs. modules: should we use inheritance or mixins?
  * Bud runtime class vs. Bud declaration module?
  * Concept of "protocols"? Async interface == protocol?
 * Syntax questions
  * Operator name clarifications (@next vs. @async)
  * Distinguish interface collections vs. private collections?
  * Distinguish channels vs. tables/scratches?
 * Allow block-local variables inside Bud rules (assign-only; essentially let bindings)

## Language Runtime
 * Efficient Evaluation?
   * Deltas?
   * Caching of hash join temporary tables
   * Batching of tuples
 * Outer join algorithm is very slow

## Analysis Features

## Libraries, Extensibility and Packaging
 * Test suite?

## Code cleanup
 * Get rid of 'require "rubygems"'
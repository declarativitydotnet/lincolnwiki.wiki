<!-- Name: LincolnDesignOutline -->
<!-- Version: 2 -->
<!-- Last-Modified: 2008/09/22 22:05:26 -->
<!-- Author: jmh -->
__strengths of overlog__
 * concise
 * surprisingly broad suitability 
  *  not just graph algorithms and recursion
  *  asynchrony/rendezvous
  *  dynamic programming, branch-and-bound
  *  …?

__issues with overlog/p2__
 * syntax
  *  unfamiliar code structure (not like any popular language)
  *  positional notation is clumsy, esp. with wide tables
 * have to write down variables/positions even when they’re unused
  *  hard to unify variables by eyeball
  *  goals: familiarity, readability
  * what would a good code-coloring editor do?
 * unclear semantics
  *  state modification and atomicity
  *  time
  *  network delays
  *  non-monotonicity (NOT, aggregates)
  *  persistence, soft state, events

__initial lincoln design__
 * a logic language (shhhhh) for parallel/distributed programming
 * syntax later
 * semantics and lowering cognitive burden
  *  transparency of complex issues
  * not as confusing if you reason about them explicitly
  * many issues familiar from other PLs
  *  THE FOLLOWING IS CONTROVERSIAL/CONFUSED: control over necessary exceptions to semantics
  * but always have a well-defined baseline
   * control is for exception handling from an ideal
  * Alternative view: you should be specifying your “exception handling” in an ideal fashion!
  * There will be common cases of exceptions we can automatically find/package
  *  integration with familiar computing ecosystem
 * languages/tools
 * systems

__the core: a bundle__
 * single-node executable program
 * monotonic (vanilla) Datalog
  *  no NOTs, aggregation, deletion
  *  “host language” objects and (scalar) functions
 * MemTables/SoftState/Events
  *  ala Boon’s thesis and P2
  * + persistent tables (Rails?)
  *  clock/periodic tables

__core event-handling__
 * Atomically (on a local node):
  1. freeze the event tables (could accept a batch of events at once)
  1. purge stale soft state
  1. run to fixpoint (“plain old datalog”)
  1. new IDB inferences “inserted” to persistent tables
  1. advance (logical) clock
 * most of this got into P2 by now
  *  time to formalize
 * this tackles many of the concerns regarding atomicity: 
  *  time, persistence, soft state, events, etc	
 * Q: transparency?
  *  use the language of atomicity?
  *  how does this play out with transactional storage?
  * Seems like this is a knotty issue of its own!!
  *  When does batching matter, and how can I control it?

__distributed bundle__
 * location specifiers
  *  configurable xport/namespace? (TCP, SMTP, RSS, etc?)
  *  Matching xport semantics with logic to guarantee behavior
  * comm delay and failures are the main reasons for control
   * also host-language code invocations
 * provide bundle decision rules for this.  two options for the programmer:
  1. global barrier via true two*phase commit
   * Clean semantics, we can implement easily
  1. failure as data 
   * exception events in a subsequent timestep
   * e.g. auto-generate a “late arrivals” stream for each relation that participates in comm
   * could make the exception relations extensible
   * might want to offer liveness detection as a built*in
 * Q: how to design language for transparency?
  *  have users specify their decision rules at the consumer (easily) as a matter of course
 * Tyson: Distributed Bundle seems to hide the notion of asynchrony implicit in communiction
  *  Maybe this is too general an abstraction

__bundle wrappers__
 * API for visible tables from the bundle
 * Deletions
  *  keys??
  *  Soft state evaporation
 * negation
 * aggregation 
 * requirement: no cycles between bundles
  *  i.e. stratified negation
  *  but programmer reasons about cycles of bundles, not “you have a rule dependency cycle containing negation”
  *  cycle-checking at module granularity relatively familiar (?)
  * E.g. Ruby forbids cyclic “require” of files
 * Tyson suggested that a better granularity might be definition of a relation
  *  i.e. all rules with the same head in Overlog

__resolving cyclic bundle__
 * Ross’ work on syntatic stratification
  *  basically: specify constraints on bundle*connectors that ensure that no data item could go round the cycle
  *  again, can we make this intuitive & transparent?

__embedding into host language__
 * goals:
  *  relevance and reality check – no more academic isolation
  *  attract programmers
  *  benefit from existing code
  *  get 1st-hand experience of imperative/declarative divide
 * Ruby first
  *  and Rails for persistence?
  *  nice fit to cloud apps
  *  good community at berkeley
 * Question: generality vs. fit
  *  do we embrace Ruby*isms a la Rails, or try to stay a separate agnostic sublanguage
  *  is it possible for lincoln to be a “dialect generator”, not a language?

__Notes__
 * Strata-level looks like dataflow!
  *  Should it be explicit?


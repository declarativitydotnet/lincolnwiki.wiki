<!-- Name: StatelogSummary -->
<!-- Version: 7 -->
<!-- Last-Modified: 2010/04/08 04:21:48 -->
<!-- Author: palvaro -->
# Summary of the Statelog Paper

The stated purpose of the statelog paper, to "serve as a unified logical framework for active and deductive rules," undersells the significance of the work, and may be part of the reason why we overlooked it in the first place (as just another active rules paper). 

I was crestfallen to discover that all of the discoveries from the first half (state update) of the dedalus paper are stated, without much fanfare, in this one.  

 * Our idea of temporal stratification is identical, as far as I can tell, to the "state-stratified semantics" of statelog (p. 14).  Given their description of how to test a dependency graph for state-stratifiability, our own test for dedalus_0 is a special case in which l \in {0,1}.
 * Our idea of temporal safety seems identical to their description of "termination" (p. 16).
 * Worst of all, the "frame rule" from example two casually illustrates the notion of tuple persistence as (interruptible) induction in time (pp. 16, 24).
 * Even our use of choice to express nondeterminism is hinted at in the conclusion.

## Interesting ideas for further exploration:

1. Composite events: 

How do we encode the fact that an action should be taken when some event G (strictly) follows an event F?  This would have been very painful to do in Overlog.

The example on page 15 seemed somewhat counterintuitive to me (reasoning about "the future" as both antecedent and consequent), but Bill disagreed.  In any case, this example is easily encoded into Dedalus:


    // fluency of 'detected' state
    detF(X)@next :- detF(X).
    // G must occur strictly _after_ F.  otherwise, no @next below.
    detf(X)@next :- F(X).
    detE(X, Y) :- detF(X), G(Y).

There is no expressivity issue, so the obvious questions are whether Dedalus is needlessly restrictive or Statelog is unnecessarily permissive for ease of programming.  This lead to a more general conversation about the language used to encode the implementation of a distributed system (in which there is a strong case for limiting, for example, the 'leap' allowed in a temporal rule) and the language used to express properties of behaviors (or equivalently, traces).  In model checking, the program implementation is typically encoded as a transition system, while the properties to be proven over runs of the system are expressed in a temporal logic.  Restrictions in Dedalus (like the restriction that temporal literals not occur in rules, or that subgoals always agree in their time variable) can certainly be relaxed in the "instantaneous time" interpretation to prove properties over the whole execution.  Thibaud points out that because of our use of choice, we will probably need to express properties that quantify universally over the possible choices.  This may imply that we need the equivalent of a branching-time logic like CTL or ACTL.

2. Procedures

The idea of modeling procedure invocation as (protected) dataflow between input and output relations is something we've played around with for some time, but the authors took this in some interesting directions.  Their motivation wasn't encapsulation for the purposes of structuring per se, but support for nested transactions and scope of visibility of intermediate changes.  IDB predicates are passed "by name" to subtransactions (via their defining rules) while EDB are passed "by value" (via copying), and the deltas produced by subtransactions are hidden from the enclosing one.

Some questions are left open about the semantics of procedures.  Because they appear in rule heads, they must are invoked in a set-oriented way.  What semantics do we even expect from procedures called over sets in this way?  Is a procedure invoked when an event occurs guaranteed to have the same behavior if two events co-occur or occur in series?

3. Nested time

The authors consider hierarchical (rather than linear) time domains in order to express the hidden scope of subtransactions, and the passage of logical time in different contexts.  When we have addressed the issue of transactions, non-atomic actions and visibility, we tend to talk in terms of rewrites to 'hidden' predicates -- to use Bill's reverse conceit, manipulating (logical) space instead of time.  Are these approaches fundamentally different?

## Stuff we all had difficulty understanding:

1. The encoding of different evaluation semantics as statelog rules in Figure 3.
2. The expressivity chart in Figure 4.
3. Many of the transactional examples, particularly the notion of "ephemeral changes."  In general (and in particular in the context of dedalus) it's hard to see why it's compelling to evaluate "what if" scenarios by "doing" something and then undoing it, when you could just construct a statement that tests the hypothetical.  Ras pointed out that the ability to express a hypothetical change in both manners is useful: if success is the common case, the "what if" analysis is wasted work (cf OCC, etc).


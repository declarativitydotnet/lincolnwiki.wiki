<!-- Name: Bill -->
<!-- Version: 21 -->
<!-- Last-Modified: 2010/05/24 22:16:14 -->
<!-- Author: wrm -->
## Urgent Todo
  * Neil Immerman claimed "all negation can be pushed down to EDB predicates if we our universe is ordered".  I told him he had solved the halting problem.  Why hasn't he?
  * If I have a successor relation, a max, and a min for all domains, then I can do theorem proving?

## Week of May 18

  === Static complexity measure ===
  * Generalization of functional dependencies for join cardinalities
  * Think about lolipop operator as a generalization of the "divide" operator: if recursions are not free (you have to pay a cost each time you go around), then you'll terminate.  Determining how much you pay each recursion will tell you how many times the recursion is executed.  Can we model this lolipop-like concept using nonpersistence through time or space?
  * Look at formalizations of DP/greedy/divide & conquer and see if they satisfy this.

  === Waiting and @nexts ===
  * Question: Is there any inherent overhead for @nexts?  i.e., what is the extent of the class of problems for which time is not a good measure of nonmonotonicity?
     * Answer: In recursion through nonmonotonicity (counting), the same group cannot have different values for the count.  If we view time as functionally dependent on the variables that comprise the group, then it is clear that no time is wasted.  So, the question becomes: "can we write our program in such a way that time (in a given recursion) will be functionally dependent on the groups for all EDBs?"

  * Question: When can we remove @nexts?
     * Unfortunately, under either the condition of two-valued well-founded semantics, or temporal stratifiability, deciding whether we can remove @nexts implies we can decide whether a Turing Machine accepts the empty language.
     * This also implies that even though there is always a rewrite to a form where the only use of @next is to guard recursion through nonmonotonicity, it's undecidable to rewrite in general.

  * Question: What about this rewrite?
     * Step 1: Add a second timestamp field, and duplicate its behavior in the first.
     * Step 2: Remove the original timestamp field where it doesn't cause temporal unstratifiability.
     * Step 3: I think the programs are equivalent (to prove)
     * If your original Dedalus program didn't have entanglement, then your program will quiesce (modulo these 2 timestamps)

  * Question: In a Dedalus program where the only use of @next is to guard recursion through nonmonotonicity, is it possible that swapping around the @nexts produces a program that takes less time?
     * 

  * Question: Is there something to say about data dependencies (in addition to coordination) reducing parallelism?

   === Theorem Proving ===
   * Question: How far can theorem proving take us in Dedalus (with/without entanglement)?
     * Query satisfiability == theorem proving for Datalog
     * Query satisfiability is decidable for monotonic Datalog.  However, non-monotonicity makes it undecidable:
       * Proof intuition (from Levy): Datalog (with negation) can simulate any Turing Machine for a finite number of steps (polynomial in the input size).  We can also write Datalog queries that decide properties such as "termination in an accepting state", etc., of these finite executions.  However, we sometimes can't talk about stuff (such as satisfiability) of these queries over all EDBs, because doing so would be making a statement about the property expressed by the query over all possible inputs to the Turing Machine.  For example, if we could decide query satisfiability, we could decide whether a TM accepts the empty language (undecidable either by Rice's Thm, or because the problem is undecidable for DFAs).

   * Question: What precisely is it about nonmonotonicity that causes theorem proving to blow up?  What other stuff causes it to blow up?  2nd-order things?  (Relationship between 2nd-order and nonmonotonicity?)
       * Might there be some relationship here between join cardinalities/recursion depth and counting?

   * Question: Can we do some reasonable theorem proving by abstracting out the nonmonotonicity from a Datalog program?  What cases does this work for?
       * If the count is not bound to a constant (! == count bound to zero), then maybe we can prove theorems.
       * Look at 2PC.  Seems either monotonic, or has a really manageable kind of nonmonotonicity?
       * How do sequences affect us

   * Question: Peter, Joe & I semi-agreed that "model checking is like theorem proving but with a partial EDB".  Can we use theorem proving to do abstraction that will help with model checking?  So, we have bounded model checking -- what about "bounded theorem proving"?  Clearly, bounding certain parts of the EDB makes theorem proving decidable again.

   === Computational Complexity of Dedalus ===
   * With entanglement: Turing Complete
     * How does this change if we restrict entanglement?  For example, comparisons with constants, comparisons with non-entangled integer types?
   * Without entanglement: has a bit of an LBA flavor, or more accurately, a "polynomially bounded automaton" (no such formalism exists)
     * Any Dedalus program w/out entanglement is equivalent to a Datalog program (with exponential input in the size of the original input)
        * One upshot: can always finitely execute a Dedalus program without entanglement
        * This changes if we consider different "temporal reductions" (i.e., different ways to remove time).  For example: "project it out", "max time", etc.


   === Algorithms and Problems ===
   * Multiple specifications of sorting
   * Data representation
   * Immerman Paper: Same input and output relations.  Program equivalent.
      * Data representation part of an algorithm
      * Partition as a cross-cutting concern?

## Week of May 4

  === Problems with syntactically inferring waiting complexity in Datalog ===
  * Cardinality of joins
     * But, a lot of algorithms we write are very special cases of joins.
        * Dynamic programming: join with the one optimal (aggregate) subproblem.
        * n-way Divide and conquer: merge n solutions (via agg?).
     * Idea: Aggregates encode key/value constraints, which may make many join cardinalities tractable.  General key/value constraints == "choice".  Use "choice" to express natural functional dependencies in these algorithms.
  * Number of recursions
     * Challenge: make convergence syntactically evident.

  === QuickSort w/ functional dependencies ===

//r1

list_elt(choice, s , e, v) :-
   choose((l1, l2), (choice_val)),
   choose((l1, l2, choice_val), (choice)),
   list_elt(l1, l2, choice, choice_val),
   list_elt(l1, l2, e, v),
   v < choice_val ? s = "L" : s = "R",
   v != choice_val.

//r2

list_next(left_e, choice),
list_next(choice, right_e) :-
   choose_max((choice), (left)),
   choose((left), (left_e)),
   choose_min((choice), (right)),
   choose((right), (right_e)),
   list_elt(choice, "L", left_e, left),
   list_elt(choice, "R", right_e, right).

 * r1 join analysis:
   * (l1, l2) -> choice_val
      * for each list ID, we pick a unique value as a pivot value
   * (l1, l2, choice_val) -> choice
      * for each pivot value in a list, we pick a unique element ID as the pivot
   * Infer: (l1, l2) -> choice
      * for each list ID, we pick a unique element ID as the pivot
   * Also infer : choice -> choice_val
   * So, we can infer that the join in the body produces one value for each distinct (l1, l2).
      * O( # distinct (l1, l2) ) waits on the choice barriers in the body

 * r1 recursion analysis:
   * From a visual inspection of the order constraints, we can see that both lists generated by this rule are strict subsets of the original.  Thus, it terminates in at most O( # distinct element IDs in original input list ).
   * No real hint on how fair the split is.  Maybe "L" always gets 0, and "R" always gets n-k.
      * In fact, this depends on how we implement the choice in the body
   * Could model split as 2nd-order choice (for each list ID, we choose two subsets) 

 * r2:
   * choice -> left
      * for each "split pair of lists" (choice of pivot), we pick the unique maximum value from the left list
   * left -> left_e
      * for each maximum value from the left list, we pick a list ID (with this value)
   * ditto for right/right_e
   * Infer choice->left_e, choice->right_e
   * So, we can infer that the join produces one value for each distinct choice.
      * Thus, O( # distinct choice ) waits on the choice barriers in the body

 * final result:
   * O( # distinct choice ) + O ( # distinct (l1, l2) ) = O( # distinct element IDs in original input list ) waiting
   * Of course, we can improve if we improve the recursion analysis.
   * Applicability not limited to quicksort


  === Merge Sort ===

//r1 -- choose a pivot

list_choice(l1, l2, id) :-
   choose((l1, l2), (id)),
   list_elt(l1, l2, id, _).

//r2 -- split into two sublists on pivot

list_elt(id, s, e, v) :-
   list_choice(l1, l2, id),
   list_elt(l1, l2, e, v),
   e < id ? : s = "L" : s = "R",
   e != id.

//r3 -- for each time, choose a minimum element

merge_min(l1, l2, e, m)@next :-
   list_choice(l1, l2, choice),
   merge_min(choice, _, e, m),
   choose_min((choice, t), (e)),
   choose_min((choice, e), (t)),
   choose((e), (m)).

//r4 -- base case for r3's recursion

merge_min(l1, l2, e, m) :-
   list_elt(l1, l2, e, m),
   list_count(l1, l2, e),
   count<e> = 1.

 * r2 analysis:
   * One id per (l1, l2)
   * Recursion analysis same as above
 * r3 analysis:
   * join is again cardinality 1
   * choose_min is like dequeue.  for each choice, we only dequeue # cardinality of the list times.

  === Shortest Path (Dynamic Prog) ===

//r1

path(new pid, x, y, 1) :-
   link(x,y).

//r2

path(new pid, x, y, c+1) :-
   link(x,z),
   bestpath(z,y).

//r3

bestpath(pid, x, y) :-
   choose_min((x,y), (c)),
   choose((c), (pid)),
   path(pid, x, y, c).

 * r3: x,y -> pid
 * waiting: # distinct x,y times.

 === Discussion ===

 * choose_min/max... aren't necessary for depth analysis.  the important part is "choice" -- functional dependency.
 * think of difference between sorting algorithms as different "functional dependency topology" over a problem space
   * take this topology graph, cut it across nodes (insert new boxes for @asyncs [choice] ).  then, "implement all the choice" (specify the boxes on the topology graph)
 * how do we reason about parallelism??
 * what's the precise class of algorithms where there's "enough functional dependencies" to express this stuff.
 * note there's no negation.  does this make the programs more amenable to proof?
 * abstraction of evaluation with functional dependencies looks a bit like abstraction by nondeterministic evaluation order of FLP


## To Do

 === The Sorting Agenda ===

Goal: argue that Datalog/Dedalus is amenable to auto-parallelization by showing how Datalog/Dedalus allows us to trade off between the number and surface of boundaries in some sorting algorithms.  Look at sorting algorithms each as points in this space.  Given one, can we optimize to another?

 1. Mergesort implementation: get away from time, make it list oriented.
    * Possibility: "one child waits for the other" as a way to eliminate time?
    * Connect on-line observation to graphs (complement graph -- exponential structure?)
       * refining constraints, e.g. "there is nothing before this thing", "there is nothing between this thing and the next one"
       * do these grow monotonically?
       * can describe all sorting algorithms this way?

 2. Nail down the function macro.  Make sure usage of _in/_out is consistent!
 3. See how the syntax highlights non-monotonicities/make it highlight them.
 4. Prove something about the monotonicity surfaces of quicksort and mergesort
    * Attempt to make this as syntactic as possible
      * Thinks to think about 
 5. Automated proof technique?

 === Meta-Evaluation ===
 * Can we "maximize the logic" in meta-evaluation?
    * Investigate PODS literature for model-theoretic interpretation of stratification

## Agenda for 03/22/2010

 * Sorting (http://docs.google.com/Doc?docid=0AbFwg528ZW5_ZHM1OG45bl82Nm1oZDJuYmQ3&hl=en)

 * C4 Progress
    * Meta-rewrite idea
       * Program is just Dedalus predicates: can persist and revoke
       * Revoke rule?  What time is it?  (How do we know we're done with the rule...)  Place guard in rule ( !invalid_at(x) ).
       * Static meta (generics, etc.) = rewrite in timesteps before EDB is true, and no meta after.
       * Fairness as correctness?

    * Is there a meta-rewrite for stratification?
       * Need to evaluate fixpoints in logic.
       * isNotAtFixPoint(predicate) <- predicate(_, _, time) !predicate(_, _, time-1) OR !predicate(_, _, time), predicate(_, _, time-1).
       * isAtFixPoint(predicate) <- !isNotAtFixPoint(predicate).
       * Seems like a problem?

    * Stratified DRed
       * Intuition: https://docs.google.com/fileview?id=0B7Fwg528ZW5_NzM2NGU4NjYtMmJmOC00ZjA1LTgwZjAtZjUwNWQxNzM5OTc0&hl=en
       * Rules: http://docs.google.com/Doc?docid=0AfQ1ep03ep4YZHo3cTh6Zl8zOTZmNWptZGNneg&hl=en&pli=1

 * Complexity papers?

## Agenda for advisor meeting on 03/15/2010

 * Deletion semantics (http://docs.google.com/Doc?docid=0AfQ1ep03ep4YZHo3cTh6Zl8zOTZmNWptZGNneg&hl=en&pli=1)

 * Sorting e-mail: time vs space

 * Temporal deductive databases


## Stuff for next week (02/23/2010)

 * Read Hellerstein Proof Sketch paper (http://berkeley.intel-research.net/maniatis/publications/ICDE2007amfm.pdf)
   * Think about composing crypto building blocks to get high-level function.  If not deterministic, then safe, close approximation?
   * Think about other conjuncts to compose crypto than "and"?
   * Think about system that does inferences on group-theoretic level.  Problem with Godel's incompleteness theorem/undecidability?
   * Set up meeting with Dawn Song to talk more about idea of crypto construct composition to form security protocols.

 * C4 Stuff
   * Think about how to express System R optimizer, subquery pullup, magic sets, etc. in meta
   * Figure out how meta execution is going to work, and modify Pete's patch to support it
   * Meeting with Neil on Friday to discuss meta patch

## Stuff for next week (02/08/2010)

 * How does crypto affect Datalog?
   * Chains of transitive closures go away with endpoint checks?
   * Bottom line(?): enable distribution of rules/constraints with certain security guarantees

 * Think of some other interesting properties
   * Completeness of provenance
   * Encryption, Integrity, etc.
 
 * Pick example and nail down syntax.  Do example in Dedalus.

 * Meet with Pete to discuss meta-programming stuff.

## Agenda for 02/01/2010

### Aspect-Oriented Programming
 * Really trivial in Overlog
    * Join points are rules, predicates (modify schema), and links of the PDG
    * Pointcuts = reflection
    * Advice = meta code for rewriting rules and changing schema of predicates.  regular code for inserting into links on the PDG
    * Weaving = rewrite meta code before executing program (static meta)
 * AOP is a good fit for security

### Trivial + Silly Example
 * Authenticated path-vector example from ICDE'09 paper.  All routers participating in protocol are trusted, links are tainted, data at principals untainted, some global secret a-priori distributed.
   * tainted(_@{X, Y}) <- prin(X), prin(Y), X != Y. //any tuple at the channel between anyone and anyone is tainted
   * Presence of global table implies we can bypass the taint of the links by creating untaintable data (e.g. sign data sent between nodes with global secret, verify on other end).
      * This course of action is implied by "links are tainted" and "data at principals is untainted" -- we need to "untaint" tainted data at the destination.
         * Would be great if you could "teach" the framework about new security constructs
      * We also need to change the schema of all tuples on links to include a signature field.

 * Trust Policy/Assumptions: Example shows "toy" trust policies based on tainted/untainted (can also add a dimension of secret/nonsecret)
   * Instead of taint tracking, we do the appropriate "untainting"
 * Security Policy: ? (all data at nodes must be untainted?)


 * Introduce additional requirement that 


## Old Stuff (Fall '09)

### RSA
   * The RSA Construct:
      * Each principal has a key-pair, keypair(Pub, Priv).
         * Simplification: To sign, encrypt with your Priv, other party verifies with your Pub.  To encrypt, encrypt with other party's Pub, they verify with their Priv.
      * Any RSA signature that is valid with respect to a public key Pub must have been generated by a corresponding private key Priv, and any RSA ciphertext that was encrypted with a public key Pub must be valid only with respect to the corresponding private key Priv.
         * This is a constraint on the provenance of signatures.


   * Assumptions:
      * To satisfy the above validity constraint, we need to make an assumption:
         * Assume RSA problem is hard (i.e. performing an RSA private-key operation without the private key)
            * e.g. Explicitly add the correct provenance to all incoming signatures to satisfy the validity constraint.
         * Or maybe more specifically, it's hard to find the nth root modulo a composite whose prime factors are unknown
         * Alternatively, we assume that some provenance is attached to all incoming signatures, and this provenance is certified by a trusted computing base (e.g. physically secure private key in a TPM)
            * TODO: Is this really a good example?

      * We also need a 1-1 non-invertible mapping between private and public keys.  1-1 ensures that a principal only knows his own private key.  Non-invertible is a hardness assumption.
         * Papers on query processing over remote data?  (Phonebook example -- can only see number if you give a name,address pair).
         * Express a meta-query/constraint that invertible mappings are hard/impossible?


      * One good property of a signature scheme is non-repudiation -- ensuring the relation between principals and signatures is a public function (total and single-valued)
         * This is entailed by the fact that there is a 1-1 mapping between public and private keys, and signature generation must use the private key.  Thus, exactly one principal (public key) is responsible for every signature.  Furthermore, since signature verification requires a public key, the relation itself must be public.

   * Policies:
      * A policy may consist of "ensure all facts in the says predicate are authenticated"

   * TODOs:
      * Come up with a general framework to express these assumptions.  Compare hardness assumption with trusted third-party assumption and try to generalize.  Also attempt to generalize on the basis of cryptographic algorithms -- look at other signature schemes.
         * Look to meta-queries that specify legal variable bindings.
         * Put some code examples on the wiki
      * Are assumptions just rules/facts to satisfy constraints?
      * What are policies?  How are they different from assumptions?
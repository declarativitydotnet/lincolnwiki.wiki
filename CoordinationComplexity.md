<!-- Name: CoordinationComplexity -->
<!-- Version: 2 -->
<!-- Last-Modified: 2010/07/05 18:53:39 -->
<!-- Author: wrm -->
*- Various logics have been proven equivalent to traditional complexity classes (Descriptive Complexity).
 - Consider FO(LFP).  This is Datalog.  Existential quantification and stratified negation (universal quantification)
 - existential quantification is embarassingly parallel (think of partitioning "exists X in P.X>5" among several nodes.  when any one node sees such an X, the next computation can immediately proceed)
 - universal quantification isn't embarassingly parallel (need to make sure you've heard from all nodes doing the quantification to be sure of the non-existence of a counterexample)
 - cloud computing: computers, b/w are cheap, but coordination (waiting) is expensive.
   - coordination: intuitively universally quantifying over some subset of the nodes
   - ALERT: If we universally quantify once, we can emulate universal quantification henceforth using existential quantification.
      - QUESTION: Is univesal quantification the right notion of coordination?
      - ANSWER: No, it's clear that universal quantification is fundamentally different from existential quantification, because you can use universal quantification (you need it) to sort.  But once you've sorted, you no longer need it.  Therefore, all algorithms in a given logic have the same coordination complexity.
      - ANSWER: Yes, assuming we consider some "parallelizability" metric, like quantifier depth (naturally captures the notion of data dependencies).  Then we can probably concoct a good story about trading off quantifier depth for universal quantification (quantifier breadth) [Needs more research by Bill].
   - the # of nodes you hear from puts you more at mercy of stragglers (hardware error that makes performance really really slow, misconfiguration, etc.)
   - thus, would like to get a sense of "the amount" of universal quantification you have to do to compute an answer
   - XXX: story comparing with message complexity [Needs more research by Bill]

 - measuring universal quantification?
   - depth: the number of times we universally quantify?  number of "quantifier alternations"?  
   - width: the width of the largest coordination
   - total? O( sum k = 0 to n of w_k ) i.e. the sum of the widths for each quantification (n of them)

 - already kind of a way to deal with depth in descriptive complexity.  some results:
   - "first order logic with polynomially much iteration" == FO(LFP) == Datalog
   - "first order logic with exponentially much iteration" == FO(PFP) == Dedalus???
   - note that "first order logic with polynomially/exponentially much iteration" does not have a notion of LFP. 
   - QUESTION: Does FO(Poly/Exp-iteration) == FO(Poly/Exp-quantifier-alternation)?
      - Yes I believe so, because we sort, then convert univ quantification into lots of existential quantifications.  We can do polynomially many "loops" (universal quantifications) between existential quantifications.
      - Should also settle whether Dedalus == PSPACE
   
 - descriptive complexity also talks about parallelism!  (CRAM model)
   - "iteration depth" (quantification depth) is parallel time with poly many processors for first order logic
   - O(k) log n-bit variables entails O(n to the k) processors
   - QUESTION: How does # of variables affect us? [Needs more research by Bill]

 - algorithms
   - look at the complexity of problems specified as logical formulas, without respect to their parallelism
   - amount of universal quantification tells us their barriers to parallelism -- alternatively "how asynchronous" the algorithm is
   - quantifier depth tells us "how much time the algorithm would take on a synchronous system" or "how much time the algorithm takes, ignoring coordination"
   - horizontal partitioning like intra-operator parallelism: every node computes a piece of the E and A quantifiers, and synchronizes on A quantifiers
      - QUESTION: other useful notions of partitioning?
   
 - "what are the various minima in terms of depth of univ quant, depth of quant, and width of univ quant I need to do to express problems of class X, or algorithm Y?" [Needs more reseach by Bill to figure out depth of existential quantification]
 - Let's look at sorting:
   - Can't expess sorting with quantifier width of O(1), because I can't express sorting with only existential quantification.
   - Can express sorting with quantifier depth of O(1), and width of n squared (not sure if this is optimal width for the depth)
   - Quicksort and Mergesort: depth O(log n), width O(n)
   
 - QUESTION: Some proof techniques for proving optimality/impossibility for problems?  Sorting was kind of a freebie for impossibility, because of the correspondence between E and A quantification and ordering.
 - QUESTION: Is this a good way to characterize the asynchronous parallelizability of an algorithm?
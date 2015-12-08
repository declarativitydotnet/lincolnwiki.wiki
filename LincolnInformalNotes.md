<!-- Name: LincolnInformalNotes -->
<!-- Version: 1 -->
<!-- Last-Modified: 2009/01/21 05:44:45 -->
<!-- Author: jmh -->
## Simplest Bundle
 * Stratified Datalog: Bundles with local, hard state tables, no deletions, no primary keys.
## Logical time
	* Show how fixpoint is computed from facts in a scripting language with a Driver and a kicker.  
	* Show how external table updates are kickers that result in (delta) recomputation.
 * Compare with Tyson's model.
## Events and Messages
 * show how a logical timestep is kicked off by an event
 * talk about what persists to the next timestep
 * later, soft state will generalize this
## Deletion, Updates and Keys
 * we already saw table insertions as the result of deduction
	* really just a performance optimization -- could always recompute them
 * introduce "delete" rules
	* these define a "mask" to hide tuples that would otherwise be in a relation
	* subtle question here of derivation counting which I think we should define as "a single neg trumps multiple pos"
		* i.e. R := R_{pos} - R{neg}
		* regardless of the derivation counts for R_{pos} and R_{neg}
		* this means that "reinsertion" is not expressible, which maybe makes sense in logic, but is troublesome. @bug
			* to get "reinsertion", you need an explicit representation of (logical) time in your data.
			* possibly we could do a "soft-state delete" by making R_{neg} a soft state relation
	* delete rules are part of the reduce block to get people thinking about them right
		* technically, R_{neg} is part of the logic block, and R is in the reduce block
		* this means that deletion "does not happen during" (is not visible in) the logic block
 * for tables with keys, insertion is update
	* i.e. a deletion and insertion
	* again, reinsertion (update to a prior value) is problematic @bug
	* again, the deletion part of update happens in the reduce block
		* temporary violation of the key constraint during the logic block.
		* could check for permanent violation after the reduce block
		* what concerns arise as a result of this? @bug
 * proper way to think of all this: as a rewriting
	* details need to be worked on here.
## Persistence Models
 * Lifetime: Hard vs. Soft State (should be easy!?)
 * Mutability: Updatable vs. append-only
 * Durability: Stored vs RAM. (Should storage be a protocol, unified with replication?)
 * Atomicity of FP computation easy to enforce on one Driver.  For distribution/parallelism, we require protocols.  Any reason to interleave FPs for a single Driver? (Relates to the question of modeling storage, since sync I/O motivates interleavings.
## Asynchrony and Distribution
 * Bundle decision rules are where this is captured

## Questions on Writing
Cook up examples that work piecemeal ... find a way to avoid making people learn the whole language at once.


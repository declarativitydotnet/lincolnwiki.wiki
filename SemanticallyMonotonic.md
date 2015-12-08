<!-- Name: SemanticallyMonotonic -->
<!-- Version: 6 -->
<!-- Last-Modified: 2010/11/21 18:31:47 -->
<!-- Author: palvaro -->

    module Majority
      include Anise
      annotator :declare
    
      def state
        super
        table :member, ['peer']
        scratch :member_cnt, ['cnt']
        interface input, :vote, ['peer', 'vote']
        table :vote_buffer, ['peer', 'vote']
        scratch :vote_cnt, ['vote', 'cnt']
        interface output, :win, ['vote']
      end
    
      declare
      def cnts
        vote_buffer <= vote
        member_cnt <= member.group(nil, count)
        vote_cnt <= vote_buffer.group(vote_buffer.vote, count)
      end
    
      declare
      def decide
        win <= join([member_cnt, vote_cnt]).map do |m, v|
          if v.cnt > m.cnt / 2
            [v.vote]
          end
        end
      end
    end


[[Image(outp.pdf)]]

This module has points of order at both aggregates.  Interpretation: if we attach a nondeterministically-ordered input (e.g., a channel) to _vote_, our outputs may be nondeterministic.  However, we intuitively know that the module as a whole is monotonic because:

 1. _member_ is a fixed set, and hence the expression `m.cnt / 2` is effectively a constant.
 2. _vote_buffer_ is a persistent table, and the semantics of *count* are such that its value monotonically increases if the cardinality of its input table monotonically increases.

We could "bless" modules like this as monotonic using arguments like the one above, and hide their implementation from the analysis, but even better would be to detect that there is no (up to some bound) set of inputs that cause the nonmonotonicity in the output.  In this case, we know that _win_ is always false and then always true.  That is, the invariant ( win -> win' ) holds when an execution is monotonic, and is violated otherwise.

This seems like a place where it's reasonable to imagine using a SAT/SMT/alloy solver.  It would need to be something that understands the domain of arithmetic constraints (SMT certain does, alloy probably does), and we'd have to individually model the semantics of aggregates wrt the other theories (but there aren't many of these).  But given that, it should be very easy to ask a solver: is there a counterexample among models of size k for which the output is nonmonotonic?  

Worth doing?

_JMH: Yes.  More generally, we should consider using a meta-rewrite TC + SAT solver to do stuff along the lines of Universal Constraint Stratification._

<!-- Name: ConstraintInferenceMeta -->
<!-- Version: 1 -->
<!-- Last-Modified: 2010/01/25 19:45:43 -->
<!-- Author: palvaro -->


    
    /* EDB for relations having the transitive property.  this represents
       the core of our axiomatization of the monotonicity properties of 
       arithmetic comparators. 
    
       <code, human-readable operator, precedence, "side">
    */
    define(transitive, keys(0), {int8, string, int8, int8});
    transitive(10, "==", 0, 0);
    transitive(9, ">=", 1, 0);
    transitive(8, ">", 2, 0);
    transitive(7, "<=", 1, 1);
    transitive(6, "<", 2, 1);
    
    define(transop_base, keys(0), {int8, string, string, string});
    define(transop, keys(0), {int8, string, string, string});
    
    /* in rule Rule, we have an (explicit) qual Var1 Op Var2
    transop_base(Rule, Var1, Var2, Op) :-
      body(Rule, Atom), atom_contains(Atom, I, _),
      operator(I, L, R, O), transitive(O, Op, _, _),
      variable(L, Var1), variable(R, Var2),
      Var1 != "_", Var2 != "_",
      p(_);
    
    
    // basis: an expression V1 Op V2 occurs in Rule.
    transop(Rule, V1, V2, Op) :-
      transop_base(Rule, V1, V2, Op);
    
    /* case 1: computing the closure of a set of variables in Rule, Op1 
       is compatible with, but dominates Op2 
       (eg if A > B and B == C, then A > C; '>' dominates '==')
    */
    transop(Rule, V1, V2, Op1) :-
      transop_base(Rule, V1, Vz, Op1),
      transop(Rule, Vz, V2, Op2),
      leftwins(Op1, Op2);
      
    // case two: right dominant case
    transop(Rule, V1, V2, Op2) :-
      transop_base(Rule, V1, Vz, Op1),
      transop(Rule, Vz, V2, Op2),
      leftwins(Op2, Op1);
    
    /* case three: (ir)reflexivity
       if we have X Op Y, we also have Y Op' X, where Op' is the complement of Op
       (eg, '<=' is the complement of '>=', '==' is the complement of '==' (b/c reflexive)
    */
    transop(Rule, V1, V2, Op2) :-
      transop(Rule, V2, V1, Op1),
      transitive(_, Op1, Prec, Side1),
      transitive(_, Op2, Prec, Side2),
      Side1 != Side2;
    
    
    define(leftwins, keys(0), {string, string});
    define(unsatisfiable, keys(0), {int8});
    
    /* views to capture shorthand for operator dominance */
    
    // rewrite the transitive relation as a comparator.
    // we give it to the left in the case of equality, arbitrarily
    leftwins(Op, Op) :-
      transitive(_, Op, _, _);
    
    leftwins(Op1, Op2) :-
      transitive(_, Op1, Prec1, Side),
      transitive(_, Op2, Prec2, Side),
      Prec1 > Prec2;
    
    // special case for equality.
    leftwins(Op1, Op2) :-
      transitive(_, Op1, _, _),
      transitive(_, Op2, _, _),
      Op2 == "==";
    
    /* satisfiability */
    
    /* given the closure of transop, unsatisfiability should be simple: precisely the existence 
       of any direct contradiction (eg, (A > A))
    */
    unsatisfiable(Rule) :-
      transop(Rule, V1, V2, Op), transitive(_, Op, Prec, _),
      V1 == V2, Prec == 2;
      
    
    // it remains to axiomatize that if A >= B and B <= A then A == B.
    
    
    /* inferring constraints across rule applications */
    define(rule_pred_mc, keys(0), {int8, string, int8, int8});
    
    /* in rule Rule, the monotonicity constraint Arg1 < Arg2 holds over head H. */
    rule_pred_mc(Rule, H, Arg1, Arg2) :-
      transop(Rule, V1, V2, Op1),
      head_contains_var(Rule, H, V1, Arg1), head_contains_var(Rule, H, V2, Arg2),
      // transop alreadys contains the various rewrites
      Arg1 != Arg2, Op1 == "<";
    
    /* now, the trouble is universal quantification. we know an mc holds
       for an IDB predicate if it holds for ALL derivations of that predicate.
       we want the or of the ands of the mcs in each derivation
      
       expressivity-wise, we need counting (or at the very least negation).
    */
    
    define(mc, keys(0), {string, int8, int8});
    // this is faked out for now, but this is the mechanism for inferring MCs over IDB preds.
    mc(Pred, Less, Greater) :-
      // !!! FORALL Rule,
      rule_pred_mc(Rule, Pred, Less, Greater);
    
    
    // and this is the mechanism for adding explicit MCs into our transitive relation.
    // for now our monotonic relation is just '<' over the integers.
    // If we have a MC Less < Greater on predicate Pred, we may infer the constraint
    // V1 < V2 for each V1 (Pred.Less) and V2 (Pred.Greater) in every rule in which Pred
    // appears in the body.
    transop(Rule, V1, V2, "<") :-
      mc(Pred, Less, Greater),
      body_contains_var(Rule, Pred, V1, Less), body_contains_var(Rule, Pred, V2, Greater),
      V1 != "_", V2 != "_";
    
    /* to aid with local stratification, etc, a view over transop where the LHS 
       occurs in the rule head
    */
    
    define(head_body_mc, keys(0), {int8, string, string, int8, int8});
    // in rule Rule, the MC between head and body H.Arg1 < H.Arg2 holds
    head_body_mc(Rule, H, B, Arg1, Arg2) :- 
      transop(Rule, V1, V2, Op),
      head_contains_var(Rule, H, V1, Arg1), body_contains_var(Rule, B, V2, Arg2),
      Op == "<";
    
    /* need to define the transitive closure of head_body_mc */
    
    define(head_body_xc, keys(0), {string, string, int8, int8});
    head_body_xc(H, B, A1, A2) :-
      head_body_mc(_, H, B, A1, A2);
    
    head_body_xc(H, B, A1, A2) :-
      head_body_mc(_, H, Z, A1, Az),
      head_body_xc(Z, B, Az, A2);
    
    
      
    define(mod_strat, keys(0), {string});
    // the predicate P, though it depends on itself through negation and hence
    // is not syntactically stratifiable, has a monotonicity constraint between 
    // bound arguments in the premises and conclusions of all possible derivations.
    // hence, it is not possible for a ground atom to depend negatively on itself.
    mod_strat(P) :-
      // FORALL constraint!!!
      depends(P, P, N), head_body_xc(P, P, _, _), N == true;
    
    
    /* metacatalog helper preds */
    
    define(body_contains_var, keys(0), {int8, string, string, int8});
    body_contains_var(Rule, P, Var, Pos) :-
      body(Rule, Hi), predicate(Hi, P, _, _),
      atom_contains(Hi, I1, Pos), variable(I1, Var),
      p(_);
    
    
    define(head_contains_var, keys(0), {int8, string, string, int8});
    head_contains_var(Rule, H, Var, Pos) :-
      head(Rule, Hi), predicate(Hi, H, _, _),
      atom_contains(Hi, I1, Pos), variable(I1, Var),
      p(_);
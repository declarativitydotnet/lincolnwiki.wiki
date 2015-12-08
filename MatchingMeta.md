<!-- Name: MatchingMeta -->
<!-- Version: 1 -->
<!-- Last-Modified: 2010/01/25 21:06:23 -->
<!-- Author: palvaro -->

    define(unified, keys(0), {int8, string, string, string});
    
    unified(Rule, Pred1, Pred2, Var) :-
      pred_var(Rule, Pred1, Ord1, Var), pred_var(Rule, Pred2, Ord2, Var),
      Ord1 != Ord2,
      Var != "_";
    
    
    define(pred_var, keys(0), {int8, string, int8, string});
    pred_var(Rule, Pred, Ord, Var) :-
      body(Rule, Atom),
      predicate(Atom, Pred, Ord, _),
      atom_contains(Atom, Expr, _),
      variable(Expr, Var),
      p(_);
    
    
    // idea: for all unified variables, rename s.t. all variable instances are unique and
    // equality quals are appropriately added to rules.
    
    // XXX first we should deal with self-bound vars (eg p(X, A, X))
    define(var_update, keys(0), {int8, string, string});
    var_update(Expr, Var, "foobar") :-
      unified(Rule, Pred1, Pred2, Var),
      predicate(Atom, Pred2, Ord, _),
      atom_contains(Atom, Expr, _),
      variable(Expr, Var);
    
    
    // update the variable.
    delete
    variable(Expr, Var) :-
      var_update(Expr, Var, _);
    
    variable(Expr, NewVar) :-
      var_update(Expr, _, NewVar);
    
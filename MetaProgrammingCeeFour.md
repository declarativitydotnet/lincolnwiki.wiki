<!-- Name: MetaProgrammingCeeFour -->
<!-- Version: 16 -->
<!-- Last-Modified: 2010/01/26 01:18:25 -->
<!-- Author: palvaro -->
# Metaprogramming in c4

## Framework

For the time being, this is just a toy project to experiment with metaprogramming against a catalog that describes parsed programs down to the terminal (variable and constant) level.  A completely different framework and schema at the same level of granularity would support the same programs.

In the current c4 implementation, a bison parser constructs an AST, which is then passed to a set of analysis routines that side-effect on it before passing it on to  the planner.  The current metaprogramming patch (attached) interacts with the AST before the analysis phase (though it could just as easily do so after), populating a set of catalog tables describing the abstract program.  It does not at this time update the AST.

A possible architecture would bypass the AST altogether in favor of the schema representation.  The parser code produced by bison would populate the catalog tables, the analysis phase would all be written in (stratified) Dedalus (I say Dedalus, and not Datalog, because we want an explicit way to update catalog relations, and @next seems like the right way to manage this), and the planner would iterate over the catalog rather than over the AST.  A less ambitious and invasive architecture would provide a re-translation back from metacatatlog into AST, allowing the rewrites without requiring rewrites of the parser and planner (but at the cost of much redundant translation.  Although it is not necessary in the latter case to rewrite the analyzer, it makes sense to do so.

## Schema

The schema is a hybrid of the Evita Raced and Logicblox representations, and the c4 AST structure.  Like Logicblox, it has a propositional flavor with low-arity tuples.  This can change, but works.

||Table Name||Attributes||Annotation||
||rule||__ruleid__||_(some unique id)_||
||atom||__atomid__||_(some unique id)_||
||head||__rule_id, atomid__||Some atoms are rule heads||
||body||__rule_id, atomid__||Some atoms are in rule bodies||
||predicate||__atomid__, name, atom_posititon, is_negated||Some atoms are predicates.  We may care about their position in the rule body, or whether they are negated||
||expression||__expressionid__||_(some unique id)_||
||atom_contains||__atomid, expressionid__, ord||An atom (basically a predicate or a qual) is associated with an ordered list of expressions.||
||expr_contains||__expression_id, child_expr__||Expressions can recursively contain expressions.||
||variable||__expression_id__, name||Or an expression can be a variable.||
||constant||__expression_id__, value||Or a constant||
||operator||__expression_id__, lhs_expr, rhs_expr, op||Or a binary infix operator over two expressions.||

== Metaprograms == 

[BoilerplateMeta Boilerplate]

[StratMeta Basic Stratification]

[ConstraintInferenceMeta Constraint Inference and Passing]

[MatchingMeta Matching and Join Rewrite]

## Test programs

[PartsExplosion Parts Explosion]

[WinProgram Win and AcyclicWin]

[UnsatisfiableMeta Unsatisfiable rules]

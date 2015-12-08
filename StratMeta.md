<!-- Name: StratMeta -->
<!-- Version: 1 -->
<!-- Last-Modified: 2010/01/25 19:43:37 -->
<!-- Author: palvaro -->
# Stratification

We will require negation or aggregation to actually find the stratification of a given program.  But this subprogram below will detect if a program is unstratifiable.


    define(depends, keys(0), {string, string, bool});
    
    depends(P, Q, N) :- 
      rulehead(X, P), rulebody(X, Q, N);
    
    /*
    depends(P, Q, N) :-
      depends(P, R, N1), depends(R, Q, N2),
      N = N1 || N2;
    *  poor man's version below **/
    
    
    depends(P, Q, N) :-
      rulehead(X, P), rulebody(X, R, N), depends(R, Q, N);
    
    depends(P, Q, true) :-
      rulehead(X, P), rulebody(X, R, N1), depends(R, Q, N2), N1 != N2;
    
    
    define(cycle, keys(0), {string, bool});
    cycle(P, N) :- depends(P, P, N);
    
    
    define(unstratifiable, keys(0), {string});
    unstratifiable(X) :- cycle(X, true);
    
    define(rulehead, keys(0), {int8, string});
    define(rulebody, keys(0), {int8, string, bool});
    
    rulehead(R, H) :-
      rule(R), head(R, Hi), predicate(Hi, H, _, _), p(_);
    
    rulebody(R, B, N) :-
      rule(R), body(R, Bi), predicate(Bi, B, _, N), p(_);
    
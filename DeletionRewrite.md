<!-- Name: DeletionRewrite -->
<!-- Version: 1 -->
<!-- Last-Modified: 2009/01/21 06:00:48 -->
<!-- Author: jmh -->
The below is what was generated on the fly at the 2nd day of the winter 2009 "retreat".  Should be thought through and finished!

    Overlog
    =======
    R(1).
    S(1).
    T(1).
    R(X) :- S(X).
    Q(X) :- R(X).
    delete R(X) :- T(X)
    R(X)?
    Q(X)?
    
    Datalog
    =======
    R(1). S(1). T(1).
    
    R'(X) :- R(X).
    Q(X) :- R'(X).
    Rneg(X) :- T(X).
    R'(X)?
    Q(X)?
    
    <--------->
    Rf(X) :- R'(X), not Rneg(X).
    Let R(X) <- Rf(X).
     NOTE: THE ABOVE IS SUFFICIENT BECAUSE Q IS PURE IDB.
    
    
    ===================
    
    Overlog
    =======
    Q(1).
    R(1).
    S(1).
    T(1).
    R(X) :- S(X).
    Q(X) :- R(X).
    delete R(X) :- T(X)
    R(X)?
    Q(X)?
    
    Datalog
    =======
    Q(1). R(1). S(1). T(1).
    
    R'(X) :- R(X).
    Q(X) :- R'(X).
    Rneg(X) :- T(X).
    R'(X)?
    Q(X)?
    
    <--------->
    Rf(X) :- R'(X), not Rneg(X).
    materialize R(X) :- Rf(X).
    
    
    WRT Boon's thesis semantics i.e. HS :- SS
    
    What is up if the head pred is in another rule?  We say all refcounting semantics bets are off?  Yuck!
    
    Or do we mean that head pred MUST be a "log" table in all rules, and perhaps declared as such in DDL, and typechecked.
    
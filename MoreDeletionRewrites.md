<!-- Name: MoreDeletionRewrites -->
<!-- Version: 3 -->
<!-- Last-Modified: 2009/01/22 06:17:23 -->
<!-- Author: palvaro -->
datalog rewrites for deletion (single stratum example):

1. (deletes) for each olg rule with a DELETE keyword on the head predicate R, rewrite as an insert rule into the new IDB predicate Rneg.  ie:


    delete 
    R(X) :- S(X);

is rewritten to  

    Rneg(X) :- S(X);
2. (cascading deletes) for each predicate T in the transitive closure of inferences from R, we ADD a rule which is a clone, replacing occurrences of the parent Z (R's transitive closure) in the body with Zneg, and replacing the head predicate T with Tneg.  ie:

    T(X) :- R(X);
    U(X) :- T(X);
    V(X) :- U(X);

remains, but the following rules are added:


    Tneg(X) :- Rneg(X);
    Uneg(X) :- Tneg(X);
    Vneg(X) :- Uneg(X);

the transitive closure of R is easily expressed as a metarule over the evita raced state:


    tcr(Head, SubGoal) :-
    	      predicate(Id, RuleId, TableId, Name, Position, AccessMethod),
    	      predicate(Id2, RuleId, TableId2, Name2, Position2, AccessMethod2),
    	      rule(Program, RuleId, RuleName, TermCnt, HeadId),
    	      HeadId == Id,
    	      Head := Name,
    	      SubGoal := Name2;
    
    tcr(Head, SubGoal) :-
    	      tcr(OldHead, SubGoal);
     	      predicate(Id, RuleId, TableId, Name, Position, AccessMethod),
    	      predicate(Id2, RuleId, TableId2, OldHead, Position2, AccessMethod2),
    	      rule(Program, RuleId, RuleName, TermCnt, HeadId),
    	      HeadId == Id,
    	      Head := Name;
    	  
    rewrite(Z) :- 
    	      tcr(Z, Cause),
    	      Cause == "R";      

3. rules are run to fixpoint (strictly monotonic semi-naive).  

4. for each negation predicate Z in the above rewrites, write a new rule whose head is Zfinal, and whose body is the conjunction of the original rule Z and the difference statement NOT Zneg, with all variables unified appropriately.  ie:


    Rfinal(X) :- R(X), notin Rneg(X);
    Tfinal(X) :- T(X), notin Tneg(X);
    [...]

this rule is evaluated in a fixpoint of its own: a second stratum is necessary to safely evaluate the notin statement.

5. finally, for every predicate Zfinal, replace Z with Zfinal.  whether this is carried out as a pointer switch/rename, or as a rewrite in which future programs replace references to R with Rfinal and write to a Rfinal', etc, is not something I will discuss.


this leads to an execution model in which for every stratum, we carry out a series of rewrites and execute 2 distinct fixpoint computations.   do I have this right?


    ---------------
    clock advances, 
    network tuples may appear
    ---------------
    evaluate stratum 0 of rewritten program
    ---------------
    FIXPOINT
    ---------------
    evaluate stratum 0 deletion logic
    ---------------
    FIXPOINT
    ---------------
    shell game; Zfinals are renamed back to Zs
    ============
    evaluate stratum 1 of rewritten program
    ---------------
    FIXPOINT
    ---------------
    evaluate stratum 1 deletion logic
    ---------------
    FIXPOINT
    ---------------
    shell game; Zfinals are renamed back to Zs
    ============
    
    [....]
    
    evaluate stratum n of rewritten program
    ---------------
    FIXPOINT
    ---------------
    evaluate stratum n deletion logic
    ---------------
    FIXPOINT
    ---------------
    shell game; Zfinals are renamed back to Zs
    ============
    LOGICAL FIXPOINT; 
    network buffers are sent
    clock advances
    network tuples may appear
    ++++++++++++++++++++++++++++++++++++++
    evaluate stratum 0 of rewritten program
    ----------------
    [.....]

it would be nice if key constraints could be expressed as rewrites into pure datalog as well, as they essentially amount to constraints that cause deletions.  a naive approach with knowlege of the desired table semantics would work like this:

Overlog:


    define(R, keys(0), {String, Integer});

Rewrite 1:


    define(R, {String, Integer});
    
    delete 
    R(X,Y2) :- 
           R(X, Y1),
           R(X, Y2),
           Y1 < Y2;

(the rewrite to pure datalog is as specified above).

this example only works because our rewrite knows that the predicate R has a column on which a global ordering can be applied: at the end of fixpoint, the R predicate will have N records and the Rneg predicate will have N-1  -- everything but the record with the minimal value of Y (assuming there are no <X,Y> duplicates!)        

if we can assume that every predicate has a hidden tuple_id column, we can express latest-insert-wins semantics this way:

Overlog:

    define(R, keys(0), {String, Integer});

Rewrite 1:

    define(R, {String, Integer});
    
    delete 
    R(X,Y1,Tid1) :- 
           R(X, Y1,Tid1),
           R(X, Y2,Tid2),
           Tid2 > Tid1;

the rewrite for composite keys is straightforward; the unification is extended:

Overlog:

    define(R, keys(0,1), {String, Integer});
Rewrite 1:

    define(R, {String, Integer});
    
    delete 
    R(X,Y,Tid1) :- 
           R(X, Y,Tid1),
           R(X, Y,Tid2),
           Tid2 > Tid1;

thinking forward, allowing users to provide the resolution rules for key conflicts might be a good idea... 




<!-- Name: DatelogPaths -->
<!-- Version: 2 -->
<!-- Last-Modified: 2009/07/21 22:18:39 -->
<!-- Author: jmh -->
what about general recursion?


    path(A, B)@N :-
        link(A, B)@N;
    
    path(A, B)@N :-
        link(A, C)@N,
        path(C, B)@N;

no problems here; just the question of whether to materialize the view.  if we do,

    path(A, B)@N+1 :-
        path(A, B)@N,
        notin del_path(A, B)@N;
    
    del_path(A, B)@N :-
        path(A, B)@N,
        del_link(A, B);
    
    // aggressive: ensure the path is deleted regardless of # of derivations
    del_path(A, B)@N :-
        path(A, B)@N,
        del_link(A, _);

hm, how do we generalize this for a purely syntactic rewrite?

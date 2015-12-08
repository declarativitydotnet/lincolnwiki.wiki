<!-- Name: UnsatisfiableMeta -->
<!-- Version: 1 -->
<!-- Last-Modified: 2010/01/25 21:49:16 -->
<!-- Author: palvaro -->

    define(i1, keys(0), {string, string});
    define(i2, keys(0), {string, string});
    define(i3, keys(0), {string});
    define(i4, keys(0), {string, string});
    
    /* kindly infer that B > D. */
    i1(A, E) :-
      i2(A, B), i3(C), i4(D, E),
      B > C,
      C > D;
    
    
    /* kindly infer that B > E. */
    i1(A, E) :-
      i2(A, B), i3(C), i4(D, E),
      B > C,
      C == D,
      D > E;
    
    
    /* hm, unsatisfiable. */
    
    i1(A, E) :-
      i2(A, B), i3(C), i4(D, E),
      B > C,
      C == D,
      D > E,
      E > B;
    
    // also unsatisfiable
    
    i1(A, E) :-
      i2(A, B), i3(C), i4(D, E),
      B > C,
      C > B;


A nice result of computing the whole constraint closure in our metaprogram is that any contradiction, of which the two rules above are examples, will result in a constraint of the form "X < X", which is easily detectable.  
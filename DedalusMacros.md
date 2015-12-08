<!-- Name: DedalusMacros -->
<!-- Version: 4 -->
<!-- Last-Modified: 2010/05/23 20:17:32 -->
<!-- Author: palvaro -->
# Macros
Recall that in the Dedalus tech report, we provided a sugar for the basic persistence template.  We flesh this out here with other useful templates in a simple macro language.

Helper functions:
 1. f_args(N) -- return a comma-separated string of N unique variable names.  E.g., f_args(3) = "A, B, C".
  * E.g., f_args(3) = "A, B, C".
 2. f_nth(N, M, X) -- return a comma separated list of variables, all of which are _don't care_ variables, except the Mth, which is given the name X.
  * E.g. f_nth(3, 2, M) = "_, M, _"
 3. f_namenth(N, M, X) -- like (1) and (2) combined.  Return a comma-separated string of variable names.  Choose names, except the Mth, which must be named X.
  * E.g. f_namenth(3, 2, M) = "A, M, B"

## Persistence

### Invocation


    persist[Name, Args, DelRelation];

### Template

    $1(f_args($2))@next :- $1(f_args($2)), notin $3(f_args($2));

### Example

    persist[p, 3, del_p];
    
    ===>
    
    p(A, B, C)@next :- p(A, B, C), notin del_p(A, B, C);

== Sequence == 

### Invocation


    sequence[Name, DeltaRelation];


### Template

    $1(X+1)@next :- $1(X),  $2(_);
    $1(X)@next :- $1(X), notin $2(_);

### Example


    sequence[s, e];
    
    ===>
    
    s(X+1)@next :- s(X), e(_);
    s(X)@next :- s(X), notin e(_);

## Queue


### Invocation


    queue[Name, Args, OrderArg];


### Template

    persist[$1_queue, $2, del_$1_queue];
    
    $1_head(min<O>) :-
      $1_queue(f_nth($2, $3, O));
    
    $1(f_args($2)) :-
      $1_head(O),
      $1_queue(f_namenth($2, $3, O));
    
    del_$1(f_args($2)) :-
      $1(f_args($2)),
      
    

### Example


    queue[q, 3, 0];
    
    ===>
    
    q_queue(A, B, C)@next :- q_queue(A, B, C), notin del_q_queue(A, B, C);
    
    q_head(min<O>) :-
      q_queue(O, _, _);
    
    q(O, A, B) :-
      q_head(O),
      q_queue(O, A, B);
    
    del_q_queue(A, B, C) :-
      q(O, A, B);
    

== Ordered Queue == 

While the queue template above will arbitrate among several implicitly order tuples that are coincident in logical time, it is not sufficient to ensure ordered processing.  Consider this program and trace:


    queue[p, 2, 0];
    persist[q, 1, del_q];
    
    q(X) :- p(X);
    
    
    p(3, "baz")@1;
    p(2, "bar")@2;
    p(1, "foo")@3;
    

It's easy to see that these tuples will not be processed in the desired order: we need to use TCP-style sequences to ensure that there are no gaps in delivery.  This leads to another template:

### Invocation


    ordered_queue[Name, Args, OrderArg];

### Template

    persist[$1_queue, $2, del_$1_queue]
    sequence[$1_seq, del_$1_queue];
    
    $1_seq(O) :- $1_bottom(O);
    
    $1(f_namenth($2, $3, O)) :-
        $1_queue(f_namenth($2, $3, O)),
        s(O);
    
    del_$1_queue(f_args($2)) :-
        $1(f_args($2));

### Example

    ordered_queue[oq, 3, 0];
    
    ===>
    
    oq_queue(A, B, C)@next :- oq_queue(A, B, C), notin del_oq_queue(A, B, C);
    oq_seq(X+1)@next :- oq_seq(X), del_oq_queue(_, _, _);
    oq_seq(X)@next :- eq_seq(X), notin del_oq_queue(_, _, _);
    
    oq_seq(O) :- oq_bottom(O);
    
    oq(O, A, B) :-
        p_queue(O, A, B),
        oq_seq(O);
    
    del_oq_queue(O, A, B) :-
        oq(O, A, B);



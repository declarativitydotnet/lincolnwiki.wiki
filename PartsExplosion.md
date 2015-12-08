<!-- Name: PartsExplosion -->
<!-- Version: 4 -->
<!-- Last-Modified: 2010/01/25 21:24:52 -->
<!-- Author: palvaro -->

    /* parts explosion */
    
    define(assembly, keys(0, 1), {string, string});
    define(subpart, keys(0, 1), {string, string});
    
    subpart(A, B) :-
      assembly(A, B);
    
    subpart(A, B) :-
      assembly(A, C),
      subpart(C, B);
    
    
    
    define(working, keys(0), {string});
    define(tested, keys(0), {string});
    define(hsp, keys(0), {string});
    
    
    hsp(X) :-
      subpart(X, Y), working(Y); 
    
    working(X) :- tested(X);
    working(X) :- subpart(X, Y), notin hsp(Y);


The subprogram defining _subpart_ is clearly stratifiable, while the component involving _hsp_ and _working_ is clearly not.  If we tell the constraint system that a monotonicity constraint holds between the arguments of the EDB relation _assembly_, however, it can infer that a monotonicity constraint then also holds over _subpart._  Hence the program is modularly stratifiable: we can see that an atom cannot depend negatively on itself, given this constraint.  We can give this constraint explictly as an annotation:


    // annotation
    mc("assembly", 0, 1);

or converting _assembly_ into an IDB predicate over EDB _assembly_base_, and allowing the system to infer the constraint from program syntax:

    // implication
    define(assembly_base, keys(0), {string, string});
    assembly(A, B) :- assembly_base(A, B), A < B;


Here's an EDB, for intuition:


    assembly("wheel", "spoke");
    assembly("wheel", "tire");
    assembly("wheel", "hub");
    assembly("frame", "fork");
    assembly("frame", "bottom bracket");
    assembly("headset", "bars");
    assembly("bike", "wheel");
    assembly("bike", "frame");
    assembly("bike", "headset");
    assembly("bike", "seat");

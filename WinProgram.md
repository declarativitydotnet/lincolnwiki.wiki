<!-- Name: WinProgram -->
<!-- Version: 2 -->
<!-- Last-Modified: 2010/01/25 21:40:23 -->
<!-- Author: palvaro -->

    define(win, keys(0), {int8});
    define(move, keys(0), {int8, int8});
    
    win(X) :- move(X, Y), notin win(Y);

Win is the textbook example of an unstratifiable program.


    define(win_acyclic, keys(0), {int8});
    define(move, keys(0), {int8, int8});
    define(move_acyclic, keys(0), {int8, int8});
    
    win_acyclic(X) :- move_acyclic(X, Y), notin win_acyclic(Y);
    
    move_acyclic(X, Y) :- move(X, Y), X < Y;


This program, however, is modularly stratifiable, and we can detect it.
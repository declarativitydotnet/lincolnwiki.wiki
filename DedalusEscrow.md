<!-- Name: DedalusEscrow -->
<!-- Version: 4 -->
<!-- Last-Modified: 2010/05/24 02:20:17 -->
<!-- Author: palvaro -->
## Interface


    xact(Account, Amount, Client, Uniq)
    balance_inq(Account, Client, Uniq)


== Program == 


    persist[xact, 4, del_xact];
    
    balance(Account, sum<Amount>) :-
        xact(Account, Amount, _, _);
    
    receipt(Account, Client, Amount, Uniq) :-
        balance(Account, Amount),
        balance_inq(Account, Client, Uniq);

## Properties

 1. xact tuples [DedalusCommuteEscrow commute] with each other.
 2. xact tuples are [DedalusIdempoteEscrow idempotent].



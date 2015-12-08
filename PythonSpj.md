<!-- Name: PythonSpj -->
<!-- Version: 3 -->
<!-- Last-Modified: 2010/10/13 18:37:50 -->
<!-- Author: nrc -->
Builtin types:
* tuple: n-ary tuple type, immutable
* set: immutable, supports efficient tests for membership, iteration, typical set-theoretic operations
 * not immutable, but there is a "frozenset" variant
 * by default, no fast way to lookup primary keys (set is indexed on entire tuple)
* dictionary
 * not immutable
 * provides key-value lookup for arbitrary key and value types

Operators over types:
* lambda: fairly severe syntax limitations (e.g., can't introduce new functions or locally-scoped variables)
* list comprehensions
* set comprehensions (Python v3)
* dictionary comprehensions (Python v3)

Relational operators: (using set comprehensions)


    >>> people = {("alice", 20, true), ("bob", 25, false)}

Select, Project:


    >>> {(p[0], p[1]) for p in people if p[2] == False}
    {('bob', 25)}

Join:


    >>> {(p[0], b[1]) for p in people for b in bands if p[0] == b[0]}
    {('bob', 'The Band'), ('alice', 'Tom Petty')}

Alternative syntax using itertools:


    >>> from itertools import *
    >>> {bp[0] for bp in product(bands, people) if bp[0][0] == bp[1][0]}
    {('bob', 'The Band'), ('alice', 'Tom Petty')}

Grouping:


    >>> def count(iter):
    ...     x = 0
    ...     for y in iter:
    ...             x = x + 1
    ...     return x
    ...
    >>> bands = bands | {("alice", "The Who")}
    >>> x = {(p[0], b[1]) for p in people for b in bands if p[0] == b[0]}
    >>> {(i[0], count(i[1])) for i in groupby(sorted(x), lambda k: k[0])}
    {('alice', 2), ('bob', 1)}

(Note that unlike SQL GROUP BY, groupby in itertools requires that its input be sorted.)
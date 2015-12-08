<!-- Name: IdempotenceNotesOne -->
<!-- Version: 2 -->
<!-- Last-Modified: 2010/01/25 23:22:07 -->
<!-- Author: palvaro -->
given functions defined as above, how can we talk about properties like idempotence?

The CS definition of idempotence is tied in with the notion of side-effects generally.  Any pure function is idempotent in the loose, CS sense of the word.  In terms of how we've defined functions, an idempotent function is one whose invocation does not change state upon which the return value of the function depends.  A function defined with only deductive rules referencing no persistent relations, for example, is idempotent.

in fact...


||Only Deductive rules||References 'persistent' relations||Analogue||
||No||Yes||arbitrary side-effecting function||
||Yes||No||pure function||
||Yes||Yes||closure||
||No||No||?? side effects, but without reference to "state"||

*note from meeting: 'references persistent relations' is not a reasonable category.*

in a sense, the definition of the sp() function in the previous example is really a closure over link, assuming that link cannot be changed once the closure is created.  

presumably the first class is quite large and there are going to be many examples of this class that are in fact 'pure' for all function inputs and EDBs.  For example, references to a persistent relation that is static throughout all invocations of a function are pure.  The property we want will depend on the context, but at a bare minimum will correspond to the intuition that an idempotent function may not change state upon which its return value may (subsequently) depend.

Functions that maintain state and reference the state in rule bodies whose heads lead transitively to the output relation may often be idempotent!  

Here's an interesting thing: the way we've defined function, to have side-effects we need to capture the call as an event in the function body.  it's not a matter of a magic sets rewrite under the covers; we need to explicitly talk about how the call is a temporal event that can change other system state.

function FUNCTION_NAME(Args...) { 
      ... body ...
} return Ret from OUTPUT_PREDICATE(Args..., Ret);

so, INPUT_PREDICATE may appear in the body.  If it does not, the function is idempotent!  But it may not be pure (eg 'time()').  in fact, this corresponds quite nicely with our intuition about idempotence in a RESTful API.


let's say that we have: 

function f(X) {
    f_out(X, X) :- f_in(X);
} return Ret from f_out(X, Ret);
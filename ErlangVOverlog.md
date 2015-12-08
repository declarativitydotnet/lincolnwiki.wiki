<!-- Name: ErlangVOverlog -->
<!-- Version: 13 -->
<!-- Last-Modified: 2009/04/07 00:31:55 -->
<!-- Author: palvaro -->
# Erlang and Overlog



== observations == 

 1. erlang and overlog are syntactically similar in many ways, and have similar message-matching behavior.

 * the main control structure in erlang is the receive loop, which matches messages signatures via what is effectively a unidirectional, pattern-extended unification. 
 * the only control structure in overlog is the rule.  an incoming message can match rule bodies via unification.
 * in both cases, messages that are unmatched remain unhanded in the queue.

 2. overlog provides a higher level of abstraction with respect to message handling.

 * dealing with round trip messages in a distributed protocol often involves testing incoming messages against local state to see which, if any, outgoing messages the given incoming message is a reply to.  
 * in erlang, this will always involve recursive traversal of a locally-managed state structure, possibly more than one.
 * in overlog, this is merely a join.
 
3. both languages blur, in different degrees, the distinction between message passing and routine invocation.

 * erlang structurally separates passing messages to processes and invoking functions, but they are very similar.  functions pattern-match invocation signatures via overloading, while receive loops match signatures via an explicit case statement.  from the perspective of the data being passed in and out, these are equivalent.  but erlang forces the programmer  (for better or worse) to reason about WHICH actor is actually performing the computation.
 * in overlog, the focus is on data rather than on actors.  the insertion of tuples into tables referenced by rules has consequences captured by other rules; sometimes the consequence is the generation of a tuple whose address field (data) indicates it belongs at a different physical location.

4. the control flow of the languages is very different.

 * despite its roots in prolog, erlang has sequential control flow.  messages and function invocations are checked against signatures in order.  once a block is matched, the instructions in the block are carried out in order.  this makes it easy to read an erlang program, because we think sequentially -- or at least have taught ourselves to interpret programs in that way.  it also means we have to think carefully about order when we write programs.

 * overlog has a logical control flow.  a new tuple can trigger any rules that match it: this means that the flow of control is not only non-sequential on the page, but non-linear; cascades of consequences can result, in no programmer-defined order.  the programmer can't, or doesn't need to (depending on how you look at it) think about using the greedy approach of instruction ordering to constrain the evaluation possibilities -- these need to be constrained by other rules over the state.  

 * to say it another way, overlog is totally data-centric, rather than just data-driven.  you can only constrain the evaluation possibilities of a program by writing rules that refer to the data and optionally modify the data.  Erlang receive loops are data driven (match an incoming message to a tuple format.  upon a match, probe state, possibly modify state, assemble results and send results), but comprise a sequence of instructions that enforce linearity and an evaluation order.

 * erlang is side-effect free by definition, being functional with assign-once.   pure datalog is also side-effect free by definition.  order of evaluation doesn't matter for stratified programs because the logic is monotonic. but it can be tricky to read a datalog program sequentially because of branching and nondeterminism.  

3. 



== close reading == 

promise counting in erlang paxos


    		{promise, Id, N, Val, AcceptorName} ->
    			IsRelevant = is_promise_relevant({promise, Id, N, Val, AcceptorName}, Phase1Record),
    			if
    				IsRelevant == false ->
    					TempPhase1Record = Phase1Record,
    					Count = 0;
    				IsRelevant == true ->
    					io:format("PRO::New promise! {promise, Id:~p, N:~p, Val:~p, AcceptorName:~p} ~n", [Id, N, Val, AcceptorName]),
    					TempPhase1Record = enqueue_promise({promise, Id, N, Val, AcceptorName}, Phase1Record),
    					Count = count_promises(Id, N, TempPhase1Record)
    			end,
    			if
    				IsRelevant == false ->
    					io:format("PRO::Discarded unrelevant promise~n"),
    					NewPhase1Record = TempPhase1Record;					 
    				(Count < Majority) -> 
    					io:format("PRO::Not enough promises so far for id:~p~n", [Id]),
    					NewPhase1Record = TempPhase1Record;
    				Count >= Majority ->
    					io:format("PRO::Got a majority of promises for id:~p N:~p~n", [Id, N]),
    					{MyVal, NewPhase1Record} = unset_timer_and_remove_from_waiting(Id, N, TempPhase1Record),
    					self() ! {process_promises, Id, N, MyVal}
    			end,
    
    [...]
    

with these helper functions defined: 

    
    count_promises(Id, N, {_, PromisesQueue}) ->
    	rec_count_promises(0, Id, N, PromisesQueue).
    
    rec_count_promises(Count, _, _, []) ->
    	Count;
    rec_count_promises(Count, Id, N, [{Id, N, _, _} | RestQueue]) ->
    	rec_count_promises((Count + 1), Id, N, RestQueue);
    rec_count_promises(Count, Id, N, [_ | RestQueue]) ->
    	rec_count_promises(Count, Id, N, RestQueue).
    
    [...]
    
    is_promise_relevant({promise, Id, N, Val, AcceptorName}, Phase1Record) ->
    	{_, Queue} = Phase1Record,
    	IsWaiting = is_waiting_for_promises(Id, N, Phase1Record),
    	if
    		IsWaiting == false -> 
    			false;
    		IsWaiting == true ->
    			not(lists:member({Id, N, Val, AcceptorName}, Queue))
    	end.
    
    is_waiting_for_promises(Id, N, Phase1Record) ->
    	{WaitingProm, _} = Phase1Record,
    	lists:any(fun({X, Y, V, Tref}) -> {X, Y, V, Tref} == {Id, N, V, Tref} end, WaitingProm).
    
    

 1. match a promise message
 2. check if the message matches an Accept request previously sent.  this involves two steps
  * iterate over stored state of sent accepts, looking for a match
  * ensure we haven't already counted the promise for this acceptor
 3. if the promise is relevant to an outstanding accept request, increment our local counter of votes.  this involves extracting the current value from our state and incrementing state in a functional programming fashion.
 4. finally, if the vote counter reaches the majority count, switch states by passing myself a "process promises' message.


promise counting in BOOM paxos:


    
    lastPromiseCnt(Master, Round, count<Agent>) :- 
            sendPromise(Master,Instance,Round,Foo,Bar,Agent);
    
    quorum(Master,Round) :- 
            priestCnt(Master,Pcnt),
    	lastPromiseCnt(Master,Round,Vcnt),
            prepare(Master, Round, _),
    	Vcnt > ( Pcnt / 2 );
    
    

thoughts:

surely is_promise_relevant is a common pattern; it implies a semi-join in my mind.  check if the data about the current incoming promise tuple matches a bid I made on the appropriate attributes, and which I am keeping around precisely in order to perform this check.  if it doesn't, I should ignore the message.

counting is lispy, which is certainly cute and somewhat elegant.  but we need to count things all the time in distributed computing, esp quorum protocols.  so rethinking these two ops as a join and a group by/count
was natural for me.  the prepare predicate captures the semi-join filter.  priestCnt, like the Majority variable in the erlang, stores the total # of acceptors.  we don't need to react to every incoming message; only when the value of the aggregate changes an invariant does computation proceed.



observation: it's hard enough to get the invariants right; the last thing I need to worry about when implementing or (god forbid) fixing a bug in paxos is scooting down lists to termination conditions.


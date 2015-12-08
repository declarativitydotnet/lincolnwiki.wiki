<!-- Name: JoeRubyExample -->
<!-- Version: 14 -->
<!-- Last-Modified: 2008/11/15 03:30:13 -->
<!-- Author: sears -->
For now, ignore the issue of defining a syntax for rules within bundles.  Many traditional options here (Datalog, SQL/LINQ, algebra/PIG), or we make up something similar to the host language.  I put a Rubyesque syntax below as an example.

More importantly, the themes are these:

 1. A `Bundle` contains a set of table/cache definitions and rules.  It is pure logic -- says nothing about execution.
 2. A `Driver` takes a Bundle (or set of Bundles?) and provides an execution context for it.  This can (optionally) include an `end` bundle, which represents the local decision rules for determining fixpoint.  
 3. Decision rules are also logic.  The example below uses a local-only `end` bundle built on a timer.  The `end` bundle runs concurrently with the Driver's bundle (so the timer starts at the beginning of Driver execution).
 4. A `Driver` executes when a "kicker" method is called on it -- this is inspired by [Ruby Ambition http://errtheblog.com/posts/63-full-of-ambition].  Unfortunately Ambition seems to be moribund.  Kickers are any of the familiar Ruby methods that iterate through elements of an enumerable.

Given all that, here's distributed shortest paths with a 5-second timeout, using Overlog notation for the rules:

    link = Table.new(@src TCP, dest TCP, cost integer)
    
    bundle allPaths
      path = Cache.new(@src TCP, dest TCP, nextHop TCP, cost integer)
    
      Overlog
      	path(@S,D,D,C) :- link(@S,D,C).
      	path(@S,D,B,C1+C2) :- link(@S,B,C1), path(@B,D,C2).
      end
    
      return(path)
    end
    
    bundle timer(ttl)
      return Overlog {out(@X, Id) :- periodic(@X, ttl, T, 0, Id).}
    end
    
    ap = Driver.new(allPaths, :end => timer(5).first)
    Overlog {minCost(@Src, Dest, argmin<Cost,NextHop>, min<Cost>) :- ap.path(@Src, Dest, NextHop,Cost).}.run

And here's the same thing, using a stylized Ruby notation for the rules:

    link = Table.new(@src TCP, dest TCP, cost integer)
    
    bundle allPaths
      path = Cache.new(@src TCP, dest TCP, nextHop TCP, cost integer)
    
      path.contains(link)
      path.contains((link*path).select {|l,p| [l.src, p.dest, p.src, l.src+p.dest] if l.dest == p.src}})
    
      return(path)
    end
    
    bundle timer(ttl)
      return periodic.select { |X, TTL, Time, 0, Id| [@X, Id] }
    end
    
    ap = Driver.new(allPaths, :end => timer(5).first)
    ap.path.collect {|a| groupby([@a.src, a.dest], argmin(a.cost, a.nextHop), min(a.cost))}

Notes:
 - In the second Ruby example, see how the `groupby` is used inside a kicker method? (`collect`, which is a synonym for `map`, taking each element of the collection object and passing it into the block.)  Can't have a `groupby` (or a `notin`) as part of a `select`, since that's not a kicker.  I think that's a nice distinction.

Now, in the second example, that last call can be replaced with an asynchronous launch of the bundle:

    outstream = ap.launch
The return type of the launch is some kind of stream object. We can decide whether that stream object is buffered, or whether it's a continuous stream that you "attach" to in some way.


Some questions:
 - What kinds of bundles are legal as end bundles?
 - Distributed `end` bundles (e.g. 2PC) will need a timer for completion.  We need a syntax to express the fact that the timer expiring terminates bundle execution.  We could have a nested `end` specification, but that seems clumsy.
 - A Driver may depend on another Driver to instantiate some tables (a la stratification).  This seems straightforward, but we may want to think about encouraging cross-Driver optimization for Drivers that don't use non-monotonic kickers.
 - For monotonic kickers, we can support pipelined execution (a la Boon's SIGMOD paper).  We should be thinking about how we thread and buffer to support that.
 - We can inherit whatever Ambition did for multiple kicker invocations on the same Driver.
 - We should think through kickers and transactions. 
   - For in-memory tables, can have isolation per Driver.
   - For persistent tables, can rely on underlying transactional DB for isolation(***)
   - I can imagine a kicker that does a DB transaction for a single Driver invocation.  I can imagine this as the default as well.  But for interactive transactions of the kind used in SQL, we need BEGIN/END TRANSACTION to live outside of kickers.  Hmm?

(***) Rusty says:  Layering isolation models is tricky:
 - We'll hit unexpected deadlocks, and perhaps broken language semantics (if the deadlocks happen at the 'wrong' time, and we're not careful/clever)
   - Example of unexpected deadlock: optimizer decides to use table scan instead of index probe, sends "select * from foo" to underlying DB.
   - Why not have lincoln define + implement its own concurrency control semantics?
 - We could use some sort of inconsistent (deadlock free) multi-version concurrency control scheme, but that is hard to reason about.
 - I haven't thought about what lower degrees of consistency mean in datalog.


Rusty says: Other thoughts:
 - Do the in-memory tables need to support begin(), commit() and abort()?  They don't in the current design...
 - What about mid-transaction network communication?  What if it's synchronous?
 - BEGIN/END TRANSACTION need to do some strange things to make any sense in the current system.  After talking to Tyson, I think this scheme works if we don't care about concurrency, and transactions aren't allowed to wait on network events:
   - Disable timer and network interrupts
   - Run until there are no more events scheduled
   - BEGIN TRANSACTION
   - ...
   - END TRANSACTION
   - Schedule deferred interrupts
   - Enable interrupts


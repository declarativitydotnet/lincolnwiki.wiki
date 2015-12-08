<!-- Name: ExplicitEvents -->
<!-- Version: 5 -->
<!-- Last-Modified: 2008/11/10 21:01:52 -->
<!-- Author: palvaro -->
this is very raw, not java integrated...


    
    EventHandler pathDriver
      case self.event
        when shortestPath.fixpoint
          send B, shortestPath.path(S,D,B,C)
        when receive( shortestPath.path(S,D,B,C) )
          schedule ( shortestPath.path(S,D,B,C) )
        when clock(10000) 
          shortestPath.finish
      end
    end
    
    Bundle shortestPath 
      path = Cache.new(@src TCP, dest TCP, nextHop TCP, cost integer)
      Overlog
      	path(S,D,D,C) :- link(S,D,C).
      	path(S,D,B,C1+C2) :- link(S,B,C1), path(B,D,X,C2).
      end
      Summary
            minCost(@Src, Dest, argmin<Cost,NextHop>, min<Cost>) :- path(@Src, Dest, NextHop,Cost).
            # notin path() is implicitly defined because path is exported.
      end
      export(path,minCost)
    end
    



<!-- Name: RubyRevision -->
<!-- Version: 4 -->
<!-- Last-Modified: 2008/10/23 21:53:54 -->
<!-- Author: jmh -->
The aggregate makes most sense if expressed in the scope of the main bundle.  Naturally, we need to prevent a bundle from consuming its own aggregates, so we should syntactically separate them.


    link = Table.new(@src TCP, dest TCP, cost integer)
    
    bundle allPaths
      path = Cache.new(@src TCP, dest TCP, nextHop TCP, cost integer)
    
      Overlog
      	path(@S,D,D,C) :- link(@S,D,C).
      	path(@S,D,B,C1+C2) :- link(@S,B,C1), path(@B,D,C2).
      end
      Summary
            minCost(@Src, Dest, argmin<Cost,NextHop>, min<Cost>) :- path(@Src, Dest, NextHop,Cost).
            # notin path() is implicitly defined because path is exported.
      end
    
      export(path,minCost)
    end
    
    bundle timer(ttl)
      out(@X, Id) :- periodic(@X, ttl, T, 0, Id).
      export(out)
    end
    
    ap = Driver.new(allPaths, :end => timer(5))
    # can now call kicker methods on exported collections from ap
    

And here's the same thing, using Rubyesque logic:
{{{
link = Table.new(@src TCP, dest TCP, cost integer)

bundle allPaths
  path = Cache.new(@src TCP, dest TCP, nextHop TCP, cost integer)
  path.contains(link)
  path.contains((link*path).select {|l,p| [l.src, p.dest, p.src, l.src+p.dest] if l.dest == p.src}})

  Summary
    minCost.contains( path.collect{ |p| groupby([@a.src,a.dest], argmin(a.cost, a.nextHop), min(a.cost)) } )
  end

  export(path, minCost)
end

bundle timer(ttl)
  out = periodic.select{ |X, TTL, Time, 0, Id| [@X, Id] }
  export(out)
end

ap = Driver.new(allPaths, :end => timer(5).first)
# can now call kicker methods on exported collections from ap

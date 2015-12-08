<!-- Name: LinqExampleSyntax -->
<!-- Version: 3 -->
<!-- Last-Modified: 2008/10/10 18:10:02 -->
<!-- Author: sears -->
# Background

LINQ's syntax looks like OO method calls embedded in an existing language.  They are evaluated by creating an expression tree of the operators the programmer requested, and then passing the operator tree to a LINQ backend.  Multiple LINQ backends exist, including:

 - LINQ to SQL
 - LINQ to XML
 - PLINQ (automatically parallelizes LINQ queries to run on an SMP
 - DryadLINQ (automatically runs LINQ queries on a cluster.  The LINQ query is partitioned into a directed acyclic graph of UNIX-pipe style processes)

C# contains first class annotations, so if you write [Associative] or [Commutative] in front of a method declaration, DryadLINQ can 'do the right thing'.  LINQ is available for most (all?) .NET languages, including C#, F# (similar to OCaml), IronPython and IronRuby.  Presumably, the choice of language is orthoganol to the LINQ backend.  Apparently, DryadLINQ will ship native DLL's to cluster machines if it has to (though no one does this in the real world...)

Here are some LINQ examples:

http://msdn.microsoft.com/en-us/vcsharp/aa336746.aspx
f
From that page:

    public void Linq86() {
       string[] words = { "cherry", "apple", "blueberry" };
    
       int longestLength = words.Max(w => w.Length);
    
       Console.WriteLine("The longest word is {0} characters long.", longestLength);
    } 

# Lincoln examples

Here is one step of shortest paths:


    public void A() { 
      var l = new SomeLinqCollectionType(
                     [[ From="argus", To="hermes", Dist="10"],
                      [ "home"   "argus",  "3"], 
                      [ "home",  "hermes", "4"]]);
      var result =
          from h in hops
          group h by h.From into g
          select new {From=h.From, To = h.To, Dist = h.Group.Min(c => c.Dist)}; 
    }

(C# supports anonymous types + type inference)

Linq doesn't have a concept of recursion.  Perhaps we could add recursion like this:


    public void B() { 
      var hops = new SomeLinqCollectionType(
                     [[ From="argus", To="hermes", Dist="10"],
                      [ "home"   "argus",  "3"], 
                      [ "home",  "hermes", "4"]]);
      do {
       var r =
          from h in hops
          group h by h.From into g
          select new {From=h.From, To = h.To, Dist = h.Group.Min(c => c.Dist)}; 
      } while(hops.append(r));  // <--- Append returns true if hops changed
    
    }

or:


    public void C() { 
      var hops = new SomeLinqCollectionType(
                     [[ From="argus", To="hermes", Dist="10"],
                      [ "home"   "argus",  "3"], 
                      [ "home",  "hermes", "4"]]);
      hops.fixpoint(from h in hops   // <- Just rewritten to above (modulo optimizations)
          group h by h.From into g
          select new {From=h.From, To = h.To, Dist = h.Group.Min(c => c.Dist)});

If we wanted two rules:

    public void D() {
    
       var links = new SomeLinqCollectionType(
                     [[ From="argus", To="hermes", Dist="10"],
                      [ "home"   "argus",  "3"], 
                      [ "home",  "hermes", "4"]]);
       var l = new Lincoln();
       var hops = new LincolnTable();
       l.addRule(hops = from links);
       l.addRule(from h in hops
          group h by h.From into g
          select new {From = h.From, To = h.To, Dist = h.Group.Min(c => c.Dist)});
       l.run();
    }

If we want ping pong:

       var l = new Lincoln();
       var PingAtA = LincolnLocalizedTable("a.cs.berkeley.edu");  // same as ping(@a, ...); or rules could say
       var PongAtB = LincolnLocalizedTable("b.cs.berkeley.edu");  // 'Nth column is the location'
    
       l.addRule(PongAtB = from PingAtA);                         // trivial LINQ expression
       l.addLocalizedEventHandler("a.cs.berkeley.edu",            // event handler runs here
                                  PongAtB,                        // on events from this table
                                  {e => Console.WriteLine(e)});
       l.spawn();  // asynchronous
    
       PingAtA.insert("hello world"); // print "eventType => INSERT, msg = "hello world" on a's console

= Semantic differences from Lincoln = 

- In LINQ, a 'row' is really just an arbitrary .NET object, so these rules could easily be pushing objects around instead of tuples.
- A 'rule' defines an arbitrary directed acyclic graph of operators, perhaps with multiple joins, etc.  Also, accessing a row is a method invocation, so you can add other types of operators fairly easily.  The DryadLINQ team can express things like a single step of EM as a single LINQ expression.  It gets turned into a very complex (and structured) dataflow graph that gets executed over clusters.  It would be hard to do that in a single datalog rule.

Here are the standard LINQ operators:

http://www.hookedonlinq.com/StandardQueryOperators.ashx

Some important ones:

 - Select
 - Project
 - Join
 - Order
 - Group
 - Partition
 - Fold
 - Map

# Stuff copied and pasted from the Dryad guys

See:

http://research.microsoft.com/research/sv/DryadLINQ/DryadLINQTutorial.docx

Here are the types of functions that DryadLinq knows about:

||Annotation  ||	Example || 	Meaning ||
||Associative ||	[Associative] ||	Delegate is associative: can be applied in any order.||
||Homomorphic ||	[Homomorphic(Left=true)] 	||Delegate commutes with partitioning: can be applied independently on partitions of a stream.  If “Left” is specified, the (two-argument) delegate commutes with partitioning only in its left input. ||
||Resource ||	[Resource(IsStateful=false)] ||	The delegate is not blocking: i.e., it can be pipelined with other operators.||

See section 5 of the docx for more information.

google cache:

http://209.85.173.104/search?q=cache:Qqj9q_xHyvIJ:research.microsoft.com/research/sv/DryadLINQ/DryadLINQTutorial.docx+linq+function+annotations+associative&hl=en&ct=clnk&cd=1&gl=us&client=firefox-a
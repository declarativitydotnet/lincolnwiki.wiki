<!-- Name: LanguageDesiderata -->
<!-- Version: 23 -->
<!-- Last-Modified: 2010/10/27 17:59:56 -->
<!-- Author: nrc -->
|| || *Ruby* || *Scala* || *Erlang* || *Python* ||
|| *Runtime Efficiency* || Fair.  Need to look into JRuby. || JVM || Compiles to native code.  Not sure how fast though.  Erlang Actors correspond to LWPs, so it should be feasible to spin up a huge number of these. || Pretty good, not as good as Java ||
|| *Static Analysis Tools* || Hardly static, but yes. || Compiler plugins || AST Transformations || ||
|| *Collection Types / Comprehensions* || Yes, block-style || Yes || List comprehensions, good built-in collections || Yes: set/list/dict comprehensions, reasonably nice builtin collection types.||
|| *DSL Support / Metaprogramming* || Yes. ||  Implicit Conversions, lenient with parenthesis, semicolon etc. || Yes.  AST transformations, higher-order functions, introspection, hot code swapping || Possible, but seems more difficult and less popular than in Ruby. ||
|| *Library Maturity / Availability (Net, Sec, Math)* || || Young, although good interoperability with Java libraries || Mature (?) || Mature.  NumPy gets a lot of mention for analytics. || 
|| *Package Manager* || Gem || [sbaz](http://www.scala-lang.org/node/6626), Maven || Who needs a package manager?  Just use OS package management || Eggs, [PyPI](http://pypi.python.org/) || 
|| *Platforms (EC2, AppEngine, Azure)* || || EC2, anyhow || If your cloud provider locks you into a particular platform, you should switch cloud providers... || AppEngine's native language || 
|| *Debuggers / REPL* || irb || scala || I think all of these languages have debuggers?  Erlang's has some nice GUI. || REPL ||  
|| *Deployment / Managment Tools for Clusters* || Capistrano? || TODO || Todo || ||  
|| *Programmer Community* (see [langpop.org](http://www.langpop.org)) || Past its growth phase, entering maturity. || Growing fast, lots of excitement || Growing, relatively small, but in the precise domain of interest. || Large and mature. ||  
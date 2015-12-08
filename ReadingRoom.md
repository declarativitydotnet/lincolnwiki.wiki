<!-- Name: ReadingRoom -->
<!-- Version: 32 -->
<!-- Last-Modified: 2009/07/24 22:38:02 -->
<!-- Author: jmh -->
## Language Stuff
 * [Mace: language support for building distributed systems](http://portal.acm.org/citation.cfm?id=1250734.1250755), SIGPLAN'07
 * [LogicBlox](http://www.logicblox.com)
   * [Bill Marczak's CIDR 2009 paper on Trust Management](http://www-db.cs.wisc.edu/cidr/cidr2009/Paper_11.pdf)
   * http://www.cse.msu.edu/~bss/chr2008-datalog.pdf.  Peter sez:
     in the context of deletion/state change semantics, this paper of theirs is worth a peek.  for one thing, they describe an evaluation strategy that sounds a lot like what we're talking about: stratify the program if you can, evaluate mini-fixpoints on individual strata, satisfy monotonicity by inducing anti-tuples into negation relations (every row that should have been deleted from p is deduced into ~p).  the correct relation after fixpoint is p - ~p.  I don't know if they considered cascades.

     this is done in service of safe-ifying a subset of operations illegal in standard datalog (negation, functions), in order to support translation of CHR constraints into datalog for execution in the LogicBlox environment.  I am not sure I understand the motivation, but this discussion is interesting in general, as they are reasoning about how to clearly specify and safely evaluate statements about how state changes (inherently non-monotonic) in a monotonic evaluation environment (semi-naive).

 * [JastAdd](http://jastadd.org)
   * [JastAdd system paper](http://www.sciencedirect.com/science/journal/01676423) and [Ekman's thesis](http://www.cs.lth.se/%7Etorbjorn/EkmanThesis.pdf)
 
 * [Pat Helland's slide dump](http://blogs.msdn.com/pathelland/archive/2009/01/20/slides-from-sql-service-broker-design-preview-from-august-2001.aspx), including his work on Dialog

 * [U-Datalog](http://portal.acm.org/citation.cfm?id=237711) state updates and static analysis stuff. [stratified negation in u-datalog](http://portal.acm.org/citation.cfm?id=987038)


    Here's Vijay Saraswat's home page: http://www.saraswat.org/
    
    And it looks like http://www.saraswat.org/ppdp05.html might be an
    interesting starting point (starting from the principle that the more
    recent stuff is probably the most complete) for logic programming
    meets temporal logic...
    
    The Janus stuff at http://www.saraswat.org/older-papers.html might
    also be interesting.
    
    Finally, it looks like
    http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.56.580 would
    be the version of constraing logic programming extended with notions
    of continuous time (think differential equations).
    
    David

 * [QuProlog](http://www.doc.ic.ac.uk/~klc/auctionsInQuP.pdf) (multithreaded Prolog)

 * [StreamIt](http://cag.csail.mit.edu/streamit/) Bill Thies' dataflow language for signal processing apps

 * Oege deMoor's group at Oxford (and [Semmle](http://semmle.com/))
    * [http://semmle.com/download-files/scam07.pdf .QL language]
    * [http://progtools.comlab.ox.ac.uk/publications/pods08 Type Inference and Optimization in Datalog] PODS '08
    * [http://semmle.com/download-files/sigmod08.pdf Adding Magic to an Optimising Datalog Compiler] SIGMOD '08

 * [Hilda](http://ecommons.library.cornell.edu/bitstream/1813/5691/1/TR2005-1991.pdf) language at Cornell for multi-tier web apps

 * [SGL](http://www.cs.cornell.edu/johannes/papers/2008/2008-Sandbox-Declarative.pdf) language at Cornell for gaming, SIGGRAPH Sandbox Symposium.

 * [Concurrent Haskell](http://www.haskell.org/ghc/docs/papers/concurrent-haskell.ps.gz), and [Tackling The Awkward Squad](http://research.microsoft.com/Users/simonpj/papers/marktoberdorf/marktoberdorf.ps.gz) -- practical Haskell techniques for handling I/O, concurrency, exceptions and FFIs.

## Theory Stuff
 * [Cardinality Abstraction for Declarative Networking Applications](http://www.mpi-sws.org/~jnavarro/papers/cav09.pdf)
 * [Operational Semantics for Declarative Networking](http://www.mpi-sws.org/~jnavarro/papers/padl09.pdf)

## System Stuff
 * [The LDL System Prototype](http://db.cs.berkeley.edu/jmh/tmp/ldlsystemproto.pdf)

 * [Paxos made live](http://www.chandrakin.com/paper2.pdf) [PaxosMadeLiveNotes notes]

 * [Paxos for System Builders](http://www.cs.jhu.edu/~jak/docs/paxos_for_system_builders.pdf)

 * [D3N: Data-Driven Declarative Networks](http://www.cl.cam.ac.uk/~ib249/research/dddn.pdf), a draft from Crowcroft's group on a functional language approach to declarative networking
 
 * [SQCK: A Declarative File System Checker](http://www.cs.wisc.edu/adsl/Publications/sqck-osdi08.pdf), OSDI '08.

 * [Building a Database on S3](http://www.dbis.ethz.ch/people/kraskat/research/publications/sigmod08-s3.pdf), SIGMOD '08.
  * (Not sure how relevant this is... ~nrc)

 * John DeTreville. Making system conﬁguration more declarative. HotOS 2005. 

 * Belaramani/Dahlin replication work:
   * [PADS: A Policy Architecture for Distributed Storage Systems](http://www.cs.utexas.edu/~nalini/papers/pads.pdf), NSDI '09.
   * [PRACTI Replication](http://www.cs.utexas.edu/~nalini/papers/practi-nsdi2006.pdf), NSDI '06.

 * [Data Engineering Bulletin 3/9 issue on cloud+DB](http://sites.computer.org/debull/A09MAR-CD.pdf)
  * There's a paper in here on a Chinese group's reimplementation of GFS, which used some similar techniques to BFS (e.g. variable block size).

 * [EndoScope](http://db.csail.mit.edu/pubs/asp-cr.pdf)

 * [Melange](http://anil.recoil.org/papers/2007-eurosys-melange.pdf) EuroSys '06: declarative packet handling

 * [Adding Magic to an Optimising Datalog Compiler](http://progtools.comlab.ox.ac.uk/publications/sigmod08) Oege de Moor, SIGMOD 2008

## Algorithms/ML
 * Greco/Zaniolo on dynamic programming and greedy algorithms: http://www.cs.ucla.edu/~zaniolo/papers/tplp01.pdf and  http://sacca.deis.unical.it/uploads/papers/AGP01_Sacca.pdf

 * [Pedro Felzenszwalb on A*](http://www.jair.org/media/2187/live-2187-3294-jair.ps)

 * [Dyna](http://dyna.org)


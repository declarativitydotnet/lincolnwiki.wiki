<!-- Name: ProposedJavaAPI -->
<!-- Version: 2 -->
<!-- Last-Modified: 2008/11/14 20:44:17 -->
<!-- Author: sears -->
# Proposed Java API

This has been implemented, but is experimental.  This page compares the current java API to the proposed bundle API.

Current primitives:
 - Execute code between logical time steps
  - Example usage: schedules events, table insertions/deletions
 - Execute code when tables are modified
  - Example: log changes made to tables during fixpoint; computing a 'diff' would be better/more correct
 - Execute code after the above logical time step completes (usually a no-op).  Three possible uses, but I haven't explored this very much:
  - Examine new table state
  - Schedule periodic / timeout based on results of above execution.
  - Restore broken events resulting from above code (only useful within terrible hacks!!!)

There is only one type of 'kicker' in the system as described; that kicker runs a single timestep.  The other kickers can probably be implemented on top of this.  In the current model, lincoln runs continuously in the background.  This provides RDBMS-style support for mulithreaded client (eg: web servers), and allows network maintenance to run continuously in the background.

Here is a (working) application's source code, w/ corresponding bundle syntax in '#' comments (this is from Slinki.java).  Java API code is on lines that start with '^'


    ...
    // attach to already running instance of lincoln
    ^ jol.core.Runtime runtime = getLincolnRuntime(/*slinki:1234*/);
    # Driver.attach("slinki:1234");
    ...
    if(wantoservepage) {
    
    ^        	InjectTuples query;
    #               Driver.stopTheWorld()  // begin atomic region
    #               Overlog { getPageResult(_); }.delete; // nuke scratch table
    
            	String desiredVersion = request.getParameter("version"); 
            	if(desiredVersion != null) { 
    ^        		query = new InjectTuples("slinki", new TableName("slinki", "getPageVersion"));
    ^    	                query.insertions().add(new Tuple(name, Integer.parseInt(desiredVersion)));
    #                       Overlog { slinki::getPageVersion(name,desiredVersion); }.run;
            	} else{ 
    ^        	        query = new InjectTuples("slinki", new TableName("slinki","getPage"));
    ^    	                query.insertions().add(new Tuple(name));
    #                       Overlog { slinki::getPage(name); }.run;
            	}
    ^	        DeltaLogger result = new DeltaLogger(runtime, new TableName("slinki", "getPageResult"));
    	        
    	        try {
    ^				Lincoln.evaluateTimestep(runtime,
    ^	    			  		   	new RuntimeCallback[] { query  },
    ^	    			  		   	new Logger[] 	      { result },
    ^	    			  		   	new RuntimeCallback[] {        });
    	        } catch (UpdateException e) {
    	        	e.printStackTrace(); //throw new ServletException(e);
    	        } catch (JolRuntimeException e) {
    	        	e.printStackTrace(); throw new ServletException(e);
    	        }
    	        String page;
    	        Integer version = 0;
    
    #               result = Overlog { getPageResult(_); }.selectAll();
    #               Driver.startTheWorld()  // end atomic region
    
    	        if(result.getInsertions().size() == 1) {
    	        	page = (String)result.getInsertions().get(0).value(0);
    	        	version = (Integer)result.getInsertions().get(0).value(1);
    	        } else {
    	        	page = "= " + name + "\nClick edit (on the right) to create this new page."; 
    	        }
    	        
    
    	        BufferedReader template = 
    	        	new BufferedReader(
    	        			new InputStreamReader(
    	        					getServletContext()
    	        					    .getResourceAsStream(
    	        					    		"/slinki-site/creole-template.html")));
    
    	        
    	        String in;
    	        response.setContentType("text/html");
    	        PrintWriter out = response.getWriter();
    
    	        while((in = template.readLine()) != null) {
    	        	out.println(in.replaceAll("__TITLE__",name)
    	        				.replaceAll("__CONTENT__",page)
    	        				.replaceAll("__MAXVERSION__",version.toString()));
    	        }
            }
    

The overlog server code is here:


    
    program slinki;
    
    import java.lang.String;
    import java.lang.Integer;
    
    define(stasisPages, keys(0,1), {String, Integer, String});
    
    define(getPage, {String});
    define(getPageVersion, {String, Integer});
    define(setPage, {String,String});
    
    define(getPageResult, {String, Integer});
    
    define(t, keys(0), {String});  // recovery hack...
    t("42");
    
    /* setPage -> stasisPages */
    
    /* XXX shouldn't be event table; t(_) should be setPage(Name,_)  */
    define(currentPage, keys(0), {String,Integer});
    currentPage(Name,max<N>)      :- t(_), stasisPages(Name,N,_);
    stasisPages(Name,N+1,Content) :- setPage#insert(Name,Content), currentPage(Name,N);
    stasisPages(Name,1,Content)   :- setPage#insert(Name,Content), notin stasisPages(Name,_,_);
    
    getPageResult(Content, N) :- getPage#insert(Name),
                                 stasisPages(Name,N,Content), currentPage(Name, N);
    
    getPageResult(Content, N) :- getPageVersion#insert(Name,N),
                                 stasisPages(Name,N,Content);

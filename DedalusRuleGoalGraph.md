<!-- Name: DedalusRuleGoalGraph -->
<!-- Version: 2 -->
<!-- Last-Modified: 2010/01/25 06:52:25 -->
<!-- Author: palvaro -->
This is very simple.

Draw a classic rule-goal graph, annotating the edges between rule nodes and goal nodes associated with negated subgoals of the rule with a (-).

Annotate the rule nodes of inductive rules with a (+).

Now drop any rule nodes so annotated, and any outgoing edges.  The resulting RGG corresponds to the _deductive reduction_ of the dedalus program.  If this reduced RGG is stratifiable, then the program is _temporally stratifiable._  And this is easily checked: the graph is stratifiable iff there are no cycles including an edge marked (-).  
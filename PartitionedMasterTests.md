<!-- Name: PartitionedMasterTests -->
<!-- Version: 3 -->
<!-- Last-Modified: 2009/03/23 19:27:34 -->
<!-- Author: palvaro -->
I've checked in a couple of fixes (a number of places where we select the partition based on file.hashCode() % pns needed to be modified to deal with hashCode() returning a negative number) and the partitioned master functionality is working.  Two pieces of bad news:

 1. I wasn't able to really push the memory usage because performance repeatably hits a cliff between 10K and 20K files, after which performance degrades from ~20 ops/sec to > 1 sec/op.  I isolated this to the always-growing stasis_success table:
  * if I cut out paxos, it doesn't hit the cliff.
  * if I replace paxos with a program that does nothing but append to stasis_success and return success, it hits the cliff at roughly the same time.
 Presumably running with stasis persistence will make this error go away, but it's odd to see such sudden and extreme degradation.

 2. The scale-down in memory consumption is not linear.  

## Test Setup
||Empty BFS Master memory usage||27M||
||# of files to create||10K||
||filename size||596B||
||# of chunks||0||

## Results
||# of masters||memory usage / master||
||1||86M||
||2||69M||
||3||59M||
||4||53M||
[[Image(pmaster.png)]]


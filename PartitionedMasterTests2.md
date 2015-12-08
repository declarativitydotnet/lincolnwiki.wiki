<!-- Name: PartitionedMasterTests2 -->
<!-- Version: 1 -->
<!-- Last-Modified: 2009/03/24 15:47:37 -->
<!-- Author: palvaro -->
## Take Two

## Test Setup
||Empty BFS Master memory usage||27M||
||# of files to create||30K||
||filename size||596B||
||# of chunks||0||
||JVM heap size||500MB||

## Results
||# of masters||memory usage / master||
||1||252M||
||2||151M||
||3||118M||
||4||101M||
[[Image(pmaster2.png)]]



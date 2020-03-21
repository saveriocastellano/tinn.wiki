This module is based on the [cpp-HyperLogLog](https://github.com/hideo55/cpp-HyperLogLog) library which implements the [HyperLogLog](https://en.wikipedia.org/wiki/HyperLogLog) algorithm.  

**HyperLogLog.addToNew**(_integer num, string value_)\
Creates a new HyperLogLog structure with `num` bit width and adds `value` to it.  
Returns an array of bytes that represents the state of the registers and must be used for further operations.
&nbsp;  
&nbsp;  
**HyperLogLog.add**(_array state, string value_)\
Restores the HyperLogLog structure from `state` and adds to it the passed `value`.  
Returns the new state.
&nbsp;  
&nbsp;  
**HyperLogLog.merge**(_array state1, array state2_)\
Creates a new HyperLogLog structure by merging the passed states and returns its state.
&nbsp;  
&nbsp;  
**HyperLogLog.getCardinality**(_array state_)\
Restores the HyperLogLog structure and returns the current estimated cardinality value.  
&nbsp;  
&nbsp;  
The following examples shows how to use HyperLogLog to count occurrences of different strings:  
```sh
var hll = HyperLogLog.addToNew(10, "string #1");
hll = HyperLogLog.add(hll,  "string #2")
hll = HyperLogLog.add(hll,  "string #3")
hll = HyperLogLog.add(hll,  "string #4")
hll = HyperLogLog.add(hll,  "string #5")
hll = HyperLogLog.add(hll,  "string #6")
hll = HyperLogLog.add(hll,  "string #7")
hll = HyperLogLog.add(hll,  "string #8")
hll = HyperLogLog.add(hll,  "string #9")
hll = HyperLogLog.add(hll,  "string #10");

var card = HyperLogLog.getCardinality(hll);

print("the cardinality after adding 10 different string values is: " + card);
```




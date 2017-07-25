Timekeeper is used to find bottlenecks by offering a lightweight way to measure time consumed by lines.

Finding bottlenecks often involves drilling further and further down in the code until one finds the line or block of code that is the culprit. To facilitate this the timekeeper structures the code blocks measured as a tree and for each measurement reports:
* % of time of whole (root)
* % of time of immediate parent
* Total time in milliseconds
* Average time per iteration in milliseconds
* Number of times this block of code was hit

```java
//Get the timekeeper. There is also a create method if one does not want to use a singleton.
Timekeeper timekeeper = Timekeeper.getSingleton();
timekeeper.startLap("A");
//Some code runs here that will be measured as lap A
Sandman.snoozeMillis(5);
timekeeper.stopAndStartLap("B");
for (int i = 0; i < 10; i++) {
	//Start lab B1. As lap B is running, B1 will be a sub-lap to B.
	timekeeper.startLap("B1");
	Sandman.snoozeMillis(1);
	timekeeper.stopLap();
}
for (int i = 0; i < 5; i++) {
	//Start lab B2. As lap B is running, B2 will be a sub-lap to B.
	timekeeper.startLap("B2");
	Sandman.snoozeMillis(20);
	timekeeper.stopLap();
}
timekeeper.stopAndStartLap("C");
//Some code runs here that will be measured as lap C
Sandman.snoozeMillis(10);
//Stop current lap, i.e. lap C
timekeeper.stopLap();
//Get results and render
timekeeper.getResults().getStr().pln();
```

Sample output of above. Results also available as JSON.
```
Name:root Tot:145ms Avg:145.47ms Hits:1
sublaps
┗━ Name:A Root:5% Parent:5% Tot:7ms Avg:7.66ms Hits:1
┗━ Name:B Root:87% Parent:87% Tot:126ms Avg:126.45ms Hits:1
   ┗━ sublaps
      ┗━ Name:B1 Root:8% Parent:10% Tot:12ms Avg:1.30ms Hits:10
      ┗━ Name:B2 Root:78% Parent:90% Tot:113ms Avg:22.67ms Hits:5
┗━ Name:C Root:8% Parent:8% Tot:11ms Avg:11.26ms Hits:1
```


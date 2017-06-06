Less verbose way to throw exceptions. Throws well formulated messages.
```java
Thrower.throwIfTrue(false).message("This is an exception message");
//
String myVar = "Non empty sgtring";
Thrower.throwIfVarEmpty(myVar, "myVar");
//
int myIntVar = 5;
Thrower.throwIfVarOutsideRange(myIntVar, "myIntVar", 0, 10);
```

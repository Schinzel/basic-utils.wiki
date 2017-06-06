Less verbose way to throw exceptions. Throws well formulated messages.
```java
Thrower.throwIfOutsideRange(value, valueName, min, max);
Thrower.throwIfEmpty(value, valueName);
Thrower.throwIfFalse(true, "A message");
```

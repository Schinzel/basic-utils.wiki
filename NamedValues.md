A collection that stores values and each value has a unique name.
 
The problems NamedValues aim to solve:
- If the values stored in a map:
    - know the key used to store them, then the data is stored in two places which is a notorious source of bugs.
    - do not know the key used to store them, then the code can be more difficult than necessary to debug.
- A personal preference is that I have an adverse reaction to null checks in code. As such, this collection is fail-fast rather than to require null checks.
- The adding value to and reading values from a map, has a lot of boiler plate code. 

```java
Instead of
map.put(fund1.getId(), fund1)
map.put(fund2.getId(), fund2)

We have
values.add(fund1)
values.add(fund2)
```


Offers fail-fast, *addAndGet*, wildcard lookups and other handy features. 
```java
class MyValue implements INamedValue {
    final String name;
    MyValue(String name){ 
        this.name = name;
    }
	[...]
	public String getName() { return this.name; }
}

NamedValues<MyValue> myCollection = NamedValues.<MyValue>create()
	.add(new MyValue("A"))
	.add(new MyValue("B"));

MyValue myVal = myCollection.get("A");
```

**Fail fast**
Do a *has* check before instead of a null check after. 
Prevents the annoying null-pointer exception. 

```java
MyValue category = myCollection.has("C")
    ? myCollection.get("C")
    : myCollection.addAndGet(new MyValue("C"));
```

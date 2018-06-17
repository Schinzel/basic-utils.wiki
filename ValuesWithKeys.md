A collection that stores values and the values know their keys.
 
The problems ValuesWithKeys aim to solve:
- If the values stored in a traditional map ...
    - ... know the key used to store them, then the data is stored in two places which is a notorious source of bugs.
    - ... do not know the key used to store them, then the code can be more difficult than necessary to debug.
- The adding value to and reading values from a map has a lot of boilerplate code. 
- A personal preference is that I have an adverse reaction to null checks in code. As such, this collection is fail-fast rather than to require null checks.

```java
Instead of
map.put(fund1.getkey(), fund1)
map.put(fund2.getKey(), fund2)

We have
values.add(fund1).add(fund2)
```


Offers `addAndGet`, wildcard lookups and other handy features. 
```java
class MyValue implements IValueWithKey {
    final String key;
    MyValue(String key){ 
        this.key = key;
    }
	[...]
	public String getKey() { return this.key; }
}

ValuesWithKeys<MyValue> myCollection = ValuesWithKeys.<MyValue>create()
	.add(new MyValue("A"))
	.add(new MyValue("B"));

MyValue myVal = myCollection.get("A");
```

**Fail fast**

Do a `has` check before instead of a null check after. 
Prevents annoying null-pointer exceptions. 

```java
MyValue value = myCollection.has("C")
    ? myCollection.get("C")
    : myCollection.addAndGet(new MyValue("C"));
```

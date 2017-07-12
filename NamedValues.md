A collection that stores values and each value has a unique name.
 
Often values stored in maps know their key used to store them, or it would help debugging if they did. 
If so, data is stored in two places, which is a notorious source for bugs. The code is less verbose and clear. 
It is not always clear what the map key is making the code harder to understand. 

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

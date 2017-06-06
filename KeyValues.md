A collection that stores values that know their own string-keys and support finding values by string-keys.
 
Many things stored in maps know their key used to store them, or it would help debugging if they did. 
If so, data is stored in two places, which is a notorious source for bugs. The code is less verbose and clear. 
It is not always clear what the map-key is making it harder to understand. 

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
class MyValue implements IValueKey {
    final String key;
    MyValue(String key){ 
        this.key = key;
    }
	[...]
	public String getKey() { return this.key; }
}

NameValues<MyValue> mySet = NameValues.<MyValue>create()
	.add(new MyValue("A"))
	.add(new MyValue("B"));

MyValue myVal = mySet.get("A");
```

**Fail fast**
Do a *has* check before instead of a null check after. 
It has the prevents the annoying null-pointer exception. 
Should the *has* check be forgotten, the error message is helpful:

*No value with argument key in collection. Class:'KeyValues' Method:'get' Props:{key:'apa' collectionName:'My nice values'}*
```java
MyValue category = mySet.has("C")
    ? mySet.get("C")
    : mySet.addAndGet(new MyValue("C"));
```

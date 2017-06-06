Solves the problem of getting an overview of a state of a system or a sub-system. 
The state can be returned as a human readable string or a JSON object.

Interface to implement:
```java
public interface IStateNode {
	State getState();
}

class MyClass implements IStateNode{
	[...]
    public State getState() {
        return State.getBuilder()
                .addProp().key("Name").val(mName).buildProp()
                .addProp().key("SomeCount").val(mCount).buildProp()
                .addProp().key("SomeVal").val(mVal).decimals(2).buildProp()
                //Add a set of children that will be rendered as a sub tree
                .addChildren("SubThingies", mChildren)
                .build();
    }
}
```

 Sample output:
```java
Name:Root SomeCount:77 SomeVal:27.01
SubThingies
┗━ Name:yt87 SomeCount:47 SomeVal:99.28
┗━ Name:y10o SomeCount:70 SomeVal:20.81
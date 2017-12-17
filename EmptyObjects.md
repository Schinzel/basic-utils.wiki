The purpose of EmptyObjects is to have all the commonly used empty objects in one class instead of spread out over Java's Collections and Apache Common's ArrayUtils and StringUtils.

```java
List<String> stringList = EmptyObjects.emptyList();
Object[] objectArray = EmptyObjects.EMPTY_OBJECT_ARRAY;
String string = EmptyObjects.EMPTY_STRING;
Map<String, Integer> map = EmptyObjects.emptyMap();
```
Get the string in the string.
```java
String input = "http://www.example.com/index.html?key1=val1&key2=val2";
//Get everything after question mark, i.e. "key1=val1&key2=val2"
SubString.create(input)
        .startDelimiter("?")
        .getStr()
        .plnWithPrefix("Query string: ");
//Get everything before question mark, i.e. "http://www.example.com/index.html"
SubString.create(input)
        .endDelimiter("?")
        .getStr()
        .plnWithPrefix("URL: ");
//Get host, i.e. "www.example.com"
SubString.create(input)
        .startDelimiter("http://")
        .endDelimiter("/index")
        .getStr()
        .plnWithPrefix("Host: ");
//First get "www.example.com/index.html", then get everything after the slash, i.e. "index.html"
SubString.create(input)
        .startDelimiter("//")
        .endDelimiter("?")
        .newSubString()
        .startDelimiter("/")
        .getStr()
        .plnWithPrefix("Page: ");
//Get everything after the second equals sign 
SubString.create(input)
        .startDelimiter("=")
        .startOccurrence(2)
        .getStr()
        .plnWithPrefix("Second value: ");
```

Output:
```java
Query string: key1=val1&key2=val2
URL: http://www.example.com/index.html
Host: www.example.com
Page: index.html
Second value: val2
```


The purpose of this class is to return environment variables.

The class tries to find the requested environment variable among the readers added to it, in the order the readers where added.

```java
IEnvironmentVariableReader environmentVariableReader = MultiEnvironmentVariableReader.builder()
    // Add a property file reader
    .varReader(new PropertyFileEnvironmentVariableReader("src/main/resources/io/schinzel/samples/sample_properties.txt"))
    // Add a reader that reads from environment variables
    .varReader(new SystemEnvironmentVariableReader())
    .build();
// The environment variables instance will go through its readers and the
// first reader to contain the argument key, will return its value
String value1 = environmentVariableReader.getValue("ape");
String value2 = environmentVariableReader.getValue("JAVA_HOME");
```
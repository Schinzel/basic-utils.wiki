The purpose of this class is to return environment variables.

The class tries to find the requested environment variable among the readers added to it, in the order the readers where added.

```java
EnvironmentVariables environmentVariables = EnvironmentVariables.builder()
	// Add a property file reader
	.varReader(new PropertyFileVarReader("properties.txt"))
	// Add a reader that reads from system environment variables
	.varReader(new SystemEnvVarReader())
	.build();
// The environment variables instance will go through its readers and the 
// first reader to contain the argument key, will return its value
String value1 = environmentVariables.getValue("ape");
String value2 = environmentVariables.getValue("JAVA_HOME");

`ConfigVarV2 configVar = ConfigVarV2.builder()`
	`// Add a property file reader`
	`.configVarReader(new PropertyFileConfigVarReader("src/main/resources/io/schinzel/samples/sample_properties.txt"))`
	`// Add a reader that reads from environment variables`
	`.configVarReader(new EnvironmentConfigVarReader())`
	`.build();`
`// The config var will go through its readers and the first reader to`
`// contain the argument key, will return its value`
`configVar.getValueAsStr("ape").writeToSystemOut();`
`configVar.getValueAsStr("JAVA_HOME").writeToSystemOut();`

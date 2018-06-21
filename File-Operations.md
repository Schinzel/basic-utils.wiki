Write a file and then read it.
```java
String fileName = "../../my_file.txt";
FileWriter.tempFileWriter()
  .fileName(fileName)
  .stringToWrite("gibbon")
  .write();
FileReader
  .read(fileName)
  .asStr()
  .writeToSystemOut();
```


Read resource file
```java
String read = ResourceReader
  .read("io/schinzel/samples/sample_resource.txt")
  .asString();
System.out.println(read);
```
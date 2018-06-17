The purpose of this class is to return config variables.
 
The class first tries to find the requested configuration variable among the system environment variable and then the constructor argument file.

```java
int port = ConfigVar.create(".env").getValue("PORT").toInt();
```
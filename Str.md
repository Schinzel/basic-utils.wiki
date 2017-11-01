A string utility class that contains the most common string operations in 
one class with less verbose syntax and less boilerplate code.

 Instead of:
```java
StringBuilder sb = new StringBuilder();
sb.append("A")
    .append(String.format( "%.2f", myDouble ))
    .append("B");
System.out.println(sb.toString());
```
 
 We have:
```java
Str.create().a("A").a(myDouble, 2).a("B").writeToSystemOut();
```

More samples:
```java
double weight = 1234.56789d;
int cost = 12000000;
Str.create()
        .atab("Boat weighs: ").a(weight, 2).anl(" kg")
        .atab("Boat costs: ").a(cost).anl(" Euros")
        .atab("Boat name:  ").aq("Boaty McBoatface").anl()
        .writeToSystemOut();
Str.create()
        .a(System.currentTimeMillis())
        //Write to file
        .writeToFile("MyTextFile.txt")
        //Print to system out with prefix
        .writeToSystemOutWithPrefix("Time now in millis: ");
```

Output:
```java
Boat weighs: 	1,234.57 kg
Boat costs: 	12,000,000 Euros
Boat name:  	'Boaty McBoatface'

Time now in millis: 1,496,736,926,150
```
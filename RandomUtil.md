```java
//Get a random string with the length 12
String str = RandomUtil.getRandomString(12);
//Get a random number between 1-200 as a string padded to length 3
//E.g. "009", "175", "035"
str = RandomUtil.create(seed).getPaddedInt(1, 200, 3);
//An array that has the argument number of cells which will be filled with
//random numbers that will sum to the argument sum
int[] arr = RandomUtil.create().getIntArray(arrayLength, arraySum);
```

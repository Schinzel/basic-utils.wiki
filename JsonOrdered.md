JSON but in the insert order is maintained. 

The code is originally from the json.org and all credit goes to the original authors. [GitHub JSON-java](https://github.com/stleary/JSON-java). Code copied 2022-12-13.

The changes in JSONObject is that the internal map is protected instead of private. JsonOrdered extends JSONObject and uses a LinkedHashMap instead of a HashMap.
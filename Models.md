# JSON Models

The library provides classes that represent the JSON concepts and structures.

***
All these classes ultimately represent a **JSONValue**. A **JSONValue** can either be a single value, or a collection of other **JSONValue**. These are represented by the abstract classes **JSONLeaf** and **JSONComposite**, respectively.

The **JSONLeaf** abstract class is then extended by the following classes, who represent their namesake basic data types:
* **JSONBoolean** - Boolean
* **JSONString** - String
* **JSONNumber** - Number
* **JSONNull** - Null

The **JSONComposite** abstract class is extended by the following classes.
* **JSONArray** - An unordered collection of values. Has the property _values_, which represents a list of **JSONValue**
* **JSONObject** - An unordered collection of key/value pairs. Has the property _values_, which represents a list of **JSONKeyValuePair**, a class that represents a pair of a string _Key_ and a **JSONValue** value


***
### Notes about the JSONValue class

The **JSONValue** class has the abstract method _accept(v: Visitor)_, which is implemented by the **JSONObject**, **JSONKeyValuePair**, **JSONArray** and **JSONLeaf** classes. The method will be explained on the next page, which details how a Kotlin class, data type or Collection can be serialized into a JSON string.
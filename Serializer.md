# The JSONVisitor() and how serialization is achieved

As stated in previous pages, the JSON structure string is created by using the Visitor pattern. The **Visitor** interface provides a set of _visit_ and _endVisit_ methods, that can be implemented as you see fit:
```   fun visit(l: JSONLeaf)
   fun visit(c: JSONComposite): Boolean
   fun visit(jsonKeyValuePair: JSONObject.JSONKeyValuePair) { }
   fun endVisit(c: JSONValue) { }
   fun endVisit(l: JSONComposite) { }
```

Each class, in turn, implements the _accept(v: Visitor)_ method, and calls their respective _visit_ method.

This pattern is reused in this project a few times to achieve some functionalities. One of which is the **Serialization**.

The **Visitor** interface is implemented in the JSONVisitor() class and the visit methods are used in a way that the Serialization of each **JSONValue** is concatenated and originate the final JSON structure string.


***

The **Visitor** pattern is also implemented as an example to create the `JSONConditionedVisitor(val filter: (JSONValue) -> Boolean): Visitor` which receives a filter function and constructs a list of **JSONValue** that passes the parameter filter function.

## Examples

``` val stringValue = JSONString("I am a JSON string!")
   var jsonSerializer = JSONVisitor()
   stringValue.accept(jsonSerializer)
   println(jsonSerializer.jsonString) 
```

You'll get the following output:

```
"I am a JSON string!"
```

***

```
// Basic data type
val numberValue = JSONNumber(4)
val booleanValue = JSONBoolean(true)

// Key Value pairs
var numberKeyValue = JSONObject.JSONKeyValuePair("number", numberValue)
val booleanKeyValue = JSONObject.JSONKeyValuePair("boolean", booleanValue)

var jsonObject = JSONObject(mutableListOf(numberKeyValue, booleanKeyValue))

var jsonSerializer = JSONVisitor()
jsonObject.accept(jsonSerializer)
println(jsonSerializer.jsonString) 
```

You'll get the following output:

```
{ "number": 4, "boolean": true }
```

***

```
// Basic data type
val numberValue = JSONNumber(4)
val booleanValue = JSONBoolean(true)

var jsonArray = JSONArray(mutableListOf(numberValue, booleanValue ))

var jsonSerializer = JSONVisitor()
jsonArray.accept(jsonSerializer)
println(jsonSerializer.jsonString) 
```

You'll get the following output:

```
[ 4, true ]
```


***


### For the JSONConditionedVisitor

```
val numberValue = JSONNumber(4)
val booleanValue = JSONBoolean(true)

var jsonArray = JSONArray(mutableListOf(numberValue, booleanValue ))

var jsonConditioned = JSONConditionedVisitor() {it -> it is JSONNumber}

jsonArray.accept(jsonConditioned)

println(jsonConditioned.values.toString()) 

```

You'll get the following output:

```
[JSONNumber(value=4)]
```

# The JSONGenerator() and how reflection is used to instantiate **JSONValue**

The JSONGenerator implements the ```buildFrom(from: Any?): JSONValue``` method and it receives primary data types, Collections or data classes. It switches between the instance of the parameter and returns an instance of the corresponding **JSONValue**. For Collections it maps each value to the corresponding **JSONValue** recursively. For data classes reflection and KClasses are utilized.

## Annotations used when generating **JSONValue**

Two annotations have been created, that are checked for when instantiating a **JSONObject** from data classes.
* **JSONIdentifier(val identifier: String)** to allow Key customization for the **JSONKeyValuePair** 
* **JSONExclude** to allow the exclusion of any annotated properties

## Examples

```
data class JSONClass(@JSONExclude val nullValue: Nothing?, @JSONIdentifier("customId") val Number: Number, val type: CustomType)
enum class CustomType {
    CustomType1, CustomType2, CustomType3
}

val json = JSONClass(null, 6, CustomType.CustomType1)

val jsonGenerator = JSONGenerator()
val jsonSerializer = JSONVisitor()

val jsonObject = jsonGenerator.buildFrom(json)
jsonObject.accept(jsonSerializer)

println(jsonSerializer.jsonString)
```

You'll get the following output:

```
{ "customId": 6, "type": "CustomType1" } 
```

***

```

val json = mutableListOf(1,null,true, "hello")

val jsonGenerator = JSONGenerator()
val jsonSerializer = JSONVisitor()

val jsonObject = jsonGenerator.buildFrom(json)
jsonObject.accept(jsonSerializer)

println(jsonSerializer.jsonString)
```

You'll get the following output:

```
[ 1, null, true, "hello" ] 
```

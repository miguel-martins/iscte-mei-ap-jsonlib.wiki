# The plugins, how they're applied and how to build your own

This library presents two simple ways to alter the viewers appearance and add more functionalities, with the use of the **Plugin** interface. It is then implemented by the **ActionPlugin** and **PresentationPlugin**.

The JSONViewer has two properties for applying these **Plugin** 

```
    @Inject
    private lateinit var presentation: PresentationPlugin

    @InjectAdd
    private var actions = mutableListOf<ActionPlugin>()
```

When building the JSONViewer, these plugins are applied over the initial setup. The **PresentationPlugin** can be used to alter the appearance of the Viewer. Each **ActionPlugin** implements an extra functionality.

With these plugins, you have access to every property of the **JSONViewer** and as such, you can customize it as you see fit.

![Plugins Example](https://user-images.githubusercontent.com/33361447/120477844-20f65700-c3a4-11eb-84e3-6d3a24ed842a.png)

Here you can see the example plugins that come with the library. The **PresentationPlugin** used here adds folder icons for the **JSONComposite** and file icons for **JSONLeaf**. It also changes the way the name of the properties appears on the Tree on the left side, to only show the **Key** of the **JSONKeyValuePair**. Finally, it doesn't render **JSONString** values.

For each **ActionPlugin** a button is created and added to the window. In this example, 3 plugins were used. 
* **EditValue** allows you to change the value of a **JSONLeaf** to a new one
* **AddProperty** allows you to add a new **JSONLeaf** to a **JSONArray**, or a new **JSONKeyValuePair** to a **JSONObject**
* **WriteJSONToFile** allows you to write a file from the currently selected **JSONValue**


***

## Where do these plugins come from and how do I add them to my **JSONViewer**?

In order to apply **Plugin** to your **JSONViewer**, you must pass your **JSONViewer** as a parameter to the library's **Injector** method `create(viewer: JSONViewer) : JSONViewer`

### Injector

An example of using the Injector is the following snippet:

```
Injector.create(JSONViewer(JSONGenerator().buildFrom(genericJsonObject))).open()
```


The Injector create method will, using reflection, look for the annotated **Plugin **properties  with the `@Inject` and `@InjectAdd` annotations and set them with instances of the plugins you want.

The plugins that are used are configured in a file. The following snippet is an example of the configuration file for the example Plugins.

```
di.properties

JSONViewer.presentation=plugins.presentation.ExamplePresentation
JSONViewer.actions=plugins.action.JSONToFileAction,plugins.action.JSONValueEditAction,plugins.action.JSONCompositeAddAction
```

Notice how the path to each file is necessary.

The Injector has 3 methods that allow you to change the following settings how you see fit
* `setPluginsLocation(location: String)` Lets you set the configuration file location. 
* `setPluginValuesSeparator(separator: String)` Lets you set the plugin value separator (For the actions). In the example the separator `","` is used. 
* `setPluginNameSeparator(separator: String)` The plugin name separator. In the example the separator `"="` is used. 

Here's an example of how you can set these separators and location to something you want.
```
    val newLocation = "newLocation"
    val newNameSeparator = "|"
    val newValueSeparator = ", "
    Injector
        .setPluginsLocation(newLocation)
        .setPluginNameSeparator(newNameSeparator)
        .setPluginValuesSeparator(newValueSeparator)
        .create(JSONViewer(JSONGenerator().buildFrom(json)))
        .open()
```

And the configuration file

```
JSONViewer.presentation|plugins.presentation.ExamplePresentation
JSONViewer.actions|plugins.action.JSONToFileAction, plugins.action.JSONValueEditAction, plugins.action.JSONCompositeAddAction
```

### Just tell me how to make my own plugins already

Now that you know how to have the **JSONViewer** to recognize and create buttons for your custom actions, by using the **Injector**, you can finally implement either the **ActionPlugin** interface, or the **PresentationPlugin** interface.

For either one you'll have to implement the `execute(viewer: JSONViewer)` method. You'll have access to the viewer and all its properties and you can edit the Viewer how you see fit. You can open new windows over the viewer **shell** or alter the **tree** structure. The **JSONViewer** provides a way to quickly update itself if you ever alter the **tree**, with the `repaint()` method.

For the **ActionPlugin** specifically, you'll also have to provide a `name`, that will be used to name the button on the **JSONViewer**.


***

## Example

A simple example of an **ActionPlugin**, with a HelloWorld print, just to get you started, would be

```
CustomExamplePlugin.kt

class CustomExamplePlugin: ActionPlugin {
    // Provide a name
    override val name: String
        get() = "Custom Plugin"

   override fun execute(viewer: JSONViewer) {
      // You have access to the shell
      val viewerShell = viewer.shell

     // To the tree aswell
     val viewerTree = viewer.tree
     // Access the currently selected TreeItem
     val currentSel = viewerTree.selection.first()

     // Finally just print a message to know your plugin is being called
     println("My first plugin!")
   }
} 
``` 

Don't forget to add your plugin to the configuration file!

```
di.properties

JSONViewer.presentation=plugins.presentation.ExamplePresentation
JSONViewer.actions=plugins.action.JSONToFileAction,plugins.action.JSONValueEditAction,plugins.action.JSONCompositeAddAction,plugins.action.CustomExamplePlugin
```
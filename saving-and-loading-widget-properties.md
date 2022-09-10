Unlike other objects in LiveCode, widgets do not remember their properties, and will return to their default values each time a stack is loaded. **Note:** LiveCode properties are maintained automatically, and do not need to be saved by the widget.

Use **OnSave()** and **OnLoad()** to solve this.

* When your stack is unloaded, your widget is sent an **OnSave** message. It returns an array which you can fill with whatever widget data you have. LiveCode saves this data along with instances of the widget in the stack file.
* This same array is sent to your widget in the **OnLoad** message.

## OnSave()
* Add the OnSave handler to the widget code. Populate and return an array to hold the properties of the widget.
* Add an element to the rProperties array for each property
* Note: LiveCode properties are automatically saved so don’t need to be explicitly stored in the array.

```lc
public handler OnSave(out rProperties as Array)
 put mContent into rProperties["content"]
 put mRotation into rProperties["rotation"]
end handler
```

## OnLoad()
* The array of saved properties is passed in as a parameter, and can be used to set the values of the private instance variables to the stored property values.
```lc
public handler OnLoad(in pProperties as Array)
 put pProperties["content"] into mContent
 put pProperties["rotation"] into mRotation
end handler
```
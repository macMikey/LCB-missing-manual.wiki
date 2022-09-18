There are a number of events sent to widgets. Check the com.livecode.widget entry in the LiveCode Builder API in the dictionary, and scroll down to Message to see all of the events available to you.
Here are the ones that you are going to want to pay attention to:

Event Name | Description
-- | --
OnCreate() | Sent to your widget when it is first created by LiveCode. This can be used to initialize default data and where applicable, reduce the burden for calculating constants etc in the onPaint handler.
OnLoad() | * Sent when the stack containing your widget opens.<br>* If you want to take an action when the card containing the widget opens, use `OnOpen()`.<br>* Does **not** fire when you first drag the widget to the stack from the tools palette. Think of this as not firing until after the first time the **OnSave()** event fires.<br>* Enables the widget to retrieve data saved on the widget.<br>Sent when your widget is about to be destroyed and enables the widget to save data set on the widget.<br/>**NOTE:** **OnSave()** preserves the variable types, so during **OnLoad()** you should not parse them into their respective types, or LiveCode will throw an error.<br>* [Advice from the Style Guide](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Style-Guide,-9.6.5#writing-load-handlers) 
OnPaint() | Sent to your widget whenever LiveCode requires it to redraw. The performance of your widget is tied primarily to this handler and should be kept as efficient as possible. 
OnSave() | Sent when your widget is about to be destroyed and enables the widget to save data set on the widget.<br>**NOTE:** **OnSave()** preserves the variable types, so during **OnLoad()** you should not parse them into their respective types, or LiveCode will throw an error. 

The [Extending LiveCode Guide](https://github.com/macMikey/LCB-missing-manual/wiki/Extending-LiveCode,-9.6.5#core-handlers) also states that you should include the `OnGeometryChanged()` handler.

The [Style Guide](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Style-Guide,-9.6.5#events) also states:
```
You should usually implement:

    onGeometryChanged(): if you have any non-trivial recomputation required to handle resizing
    onMouseDown()/onMouseUp()/onMouseMove(): always post these to script in order to behave like a classic control
```
There are a number of events sent to widgets. Check the com.livecode.widget entry in the LiveCode Builder API in the dictionary, and scroll down to Message to see all of them.
Here are the ones that you are going to want to pay attention to:

Event Name | Description
-- | --
OnCreate() | Sent to your widget when it is first created by LiveCode. This can be used to initialize default data and where applicable, reduce the burden for calculating constants etc in the onPaint handler.
OnLoad() | Sent when your widget is created and enables the widget to retrieve data saved on the widget. [Advice from the Style Guide](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Style-Guide,-9.6.5#writing-load-handlers)
OnPaint() | Sent to your widget whenever LiveCode requires it to redraw. The performance of your widget is tied primarily to this handler and should be kept as efficient as possible.
OnGeometryChanged () |Sent when the control is changed in size.
OnSave() | Sent when your widget is about to be destroyed and enables the widget to save data set on the widget.

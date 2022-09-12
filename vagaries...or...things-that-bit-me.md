after going through the widget course, and checking the manual, these are things that still bit me, but are not included in [how do i...](https://github.com/macMikey/LCB-missing-manual/wiki/how-do-i...)

## Case-Sensitivity
* identifiers, i.e. vars and handlers, cannot be all lower-case
``` 
variable i as Integer --nope
variable I as Integer --yep
```
* Per the [LCB Language Reference](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#case-sensitivity),LCB is case-sensitive when it comes to language keywords, **but** not when it comes to identifiers (var names, etc.).
* commands are lowercase, which means, even though you have to use uppercase when declaring a variable, you use lowercase to coerce or to check its type.


## execute script
`execute script` allows you to make calls from LCB to LCS, ***but*** you cannot do this until the `OnLoad()` and `OnCreate()` events have achieved, so trying to output values, using the sample [Answer](https://github.com/macMikey/LCB-missing-manual/wiki/how-do-i...#answer) or [Message](https://github.com/macMikey/LCB-missing-manual/wiki/how-do-i...#answer) code in this wiki won't work.


## Declaring vars
unlike LCS, in which everything is an **any** or a **variant**, LCB is typed
**BUT** it tries to implicitly-type unless it bumps into a var that has not been assigned either a type or a value has been assigned
* loop control variables must be typed before the loop begins
* unlike with LCS, you can't pass vars that have not been declared/assigned


## Rebuilding during debugging using the Extension Builder
1. You do not have to re-load the .lcb file to re-build/re-test, but, there is no "clear" button for the output/log, and re-testing does not clear it, so the fastest way to get a clear output/log field is to re-load.
2. The Extension Builder seems to stop after the first error that it encounters, so...yeah.

[more on typing](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#variables)


## Handlers
* `handler myHandler` is ended with `end handler` not `end myHandler`
* all handler calls are treated as functions - always put parameters in parentheses
* you have to **exactly** match the number of parameters defined in the handler
* you can't `exit` a handler

[handler types](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#handler-types)

[handler syntax](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#handlers)

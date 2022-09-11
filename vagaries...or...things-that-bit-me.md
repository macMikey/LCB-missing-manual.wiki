or...things that tripped me up that i did not include in [how do i...](https://github.com/macMikey/LCB-missing-manual/wiki/how-do-i...)
## Case-Sensitivity
* identifiers, i.e. vars and handlers, cannot be all lower-case
``` 
variable i as Integer --nope
variable I as Integer --yep
```
* LCB is case-sensitive when it comes to language keywords, **but** identifiers are not.


## Declaring vars
unlike LCS, in which everything is an **any** or a **variant**, LCB is typed
**BUT** it tries to implicitly-type unless it bumps into a var that has not been assigned either a type or a value has been assigned
* loop control variables must be typed before the loop begins
* unlike with LCS, you can't pass vars that have not been declared/assigned

[more on typing](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#variables)


## Handlers
* `handler myHandler` is ended with `end handler` not `end myHandler`
* all handler calls are treated as functions - always put parameters in parentheses
* you have to **exactly** match the number of parameters defined in the handler
* you can't `exit` a handler

[handler types](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#handler-types)

[handler syntax](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#handlers)

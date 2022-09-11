it's not LiveCode Script. the syntax is different. in some ways, those differences are subtle.

## exit a handler
You don't. You branch around to the bottom.


## is not a number
*is not* is not a thing. *not()* is a thing
```
not ( myVar is a number )
```


## item n of someVar
you have to split the text into an array, first.
```
split someVar by "," into someVarAsAnArray
put element n of someVarAsAnArray into whatever
```


## repeat with i = 1 to n
you have to specify *up* or *down*
* going up
```
repeat with i from 1 up to n
```
* going down
```
repeat with i from 1 down to n
```
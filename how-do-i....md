it's not LiveCode Script. the syntax is different. in some ways, those differences are subtle.

## item n of someVar
you have to split the text into an array, first.
```
split someVar by "," into someVarAsAnArray
put element n of someVarAsAnArray into whatever
```
you have to specify *up* or *down*
## repeat with i = 1 to n
You have to 
going up
```
repeat with i from 1 up to n
```
going down
```
repeat with i from 1 down to n
```

## check if var is not a number
*is not* is not a thing. **not()** is a thing
```
not ( myVar is a number )
```
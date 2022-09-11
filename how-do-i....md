It's not LiveCode Script. The syntax is different. In some ways, those differences are subtle.

## item n of someVar
```
split someVar by "," into someVarAsAnArray
put element n of someVarAsAnArray into whatever
```

## repeat with i = 1 to n
going up
```
repeat with i from 1 up to n
```
going down
```
repeat with i from 1 down to n
```

## check if var *is not a number*
```
not ( myVar is a number )
```
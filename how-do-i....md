## item n of someVar
*item* does not exist in lcb. instead, you have to write something like
```
split someVar by "," into someVarAsAnArray
repeat for each element someElement in someVarAsAnArray
   --do something
end repeat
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
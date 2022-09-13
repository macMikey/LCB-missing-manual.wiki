(this is in progress, just accumulating notes)

* Answer()
* Message()
* log Value [ with arguments ]
e.g.
```
variable tList as List
get property "name" of my script object
push the result onto tList

get property "id" of my script object
push the result onto tList

log "Widget %@ has id %@" with tList
```

then in the script of the widget...
```
on logChanged pLog
    write pLog to stdout -- or put, or answer
end logChanged
```
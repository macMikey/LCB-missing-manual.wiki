after going through the widget course, and checking the manual, these are things that still bit me, but are not included in [how do i...](https://github.com/macMikey/LCB-missing-manual/wiki/how-do-i...)

## Case-Sensitivity
* identifiers, i.e. vars and handlers, cannot be all lower-case
``` 
variable i as Integer --nope
variable I as Integer --yep
```
* The [LCB Style Guide](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Style-Guide,-9.6.5), frowns on this style, and would instead have you call it tI. Is it mandatory? No.
* Per the [LCB Language Reference](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#case-sensitivity),LCB is case-sensitive when it comes to language keywords, **but** not when it comes to identifiers (var names, etc.).
* commands are lowercase, which means, even though you have to use uppercase the type when declaring a variable, you use lowercase to coerce or to check its type.
```
variable myVar as string -- NO
variable myVar as String -- yes

if myVar is a String -- NO
if myVar is a string -- yes
```



## Handlers

* `handler myHandler` is ended with `end handler` not `end myHandler`
* all handler calls are treated as functions - always put parameters in parentheses
* you have to **exactly** match the number of parameters defined in the handler
* you can't `exit` a handler

[handler types](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#handler-types)

[handler syntax](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#handlers)




## Inline documentation
In case you missed it: to write documentation for your widget that will appear in the LiveCode dictionary, the comment block must begin with `/**` (two asterisks), not `/*`



## `is not`, `is not a`

* `is not a` (for checking a variable type, for instance) is not valid, ever.
* `is not` is ok: comparing values or objects, or these uses: `is not empty`, `is not nothing`, `is not within`, `is not among`
* In most other circumstances, though, you are going to be stuck writing `not` with `is`, like if you are trying to write `myVar is not a String`, instead you have to write `not (myVar is a String)`
* Check the dictionary for when `is not` is valid. Just search `is not`



## LiveCode Script number passing to LiveCode Builder

Numbers are sent as strings from LiveCode Script to LiveCode Builder. This includes numerically-indexed arrays, so you have to
* parse the string as a number on the way in
* format the number as a string on the way out



## Parsing

* the `optional` keyword can be your friend. `optional` means that a variable of a given type can be that type or `nothing` (null). This is useful, when, for example you are trying to determine if a string represents a number or not, because ***if you do not use `optional` in this case, trying to parse the string will not throw an error. it will simply stop executing your code, silently.***
```
variable tNum as optional Number

parse "aaaa" as number into tNum -- will stop execution if you did not use the OPTIONAL keyword
if tNum is nothing then
	put 0 into tNum
end if
```



## post

From the "Words Mean Things" counter, in the dictionary for **postToScriptObject**, in the *Arguments*, you see "A list of arguments for the message." ***That is literal** - you must pass a **list**. The good news is that bracketing the output works to coerce the type:

```
post "menuPick" with  [ tItemName ]
```





## property getters and setters

From [LCB Language Reference](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#properties)
Type | Can be a variable | Can be a handler | Argument in | Return Value
--|--|--|--|--
Getter | Yes | Yes | NONE | MUST
Setter | Yes | Yes | MUST, one only | NONE



## property names

I have [two lists of property names that LCB states are to be handled with care](https://github.com/macMikey/LCB-missing-manual/wiki/properties), however those lists are not complete. If you attempt to use a property name, and it does not show up in the PI as you would expect, you might be using an already-defined property name, so see the [properties page](https://github.com/macMikey/LCB-missing-manual/wiki/properties) for advice on managing them, and then submit an issue so we can add it to the list.



## private vs. public
Definitions are [private by default](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference#definitions)

## Rebuilding during debugging using the Extension Builder

1. You do not have to re-load the .lcb file to re-build/re-test, but, there is no "clear" button for the output/log, and re-testing does not clear it, so the fastest way to get a clear output/log field is to re-load.
2. The Extension Builder seems to stop after the first error that it encounters, so...yeah.

[more on typing](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#variables)



## Type coercion issues (coercing a var to the same type)

using `formatted as string` on a String will cause a silent failure. See the `mTest formatted as string` line in the `Answer` call. If you change all the types, and leave the `mTest formatted as string`, everything works. Note that this code uses the [Answer](https://github.com/macMikey/LCB-missing-manual/wiki/how-do-i...#answer) "How Do I" code, also available in the snippets in the repo.
```
private variable mTest as String

handler setTest(in pTest as String) returns nothing
	put pTest into mTest
	Answer ( "mTest is:" && mTest formatted as string , "" , "" ) -- mTest formatted as string causes silent failure
end handler
```
The `mTest formatted as string` will cause the above to fail silently. [Bug 23933](https://quality.livecode.com/show_bug.cgi?id=23933)



## Integer≡Number≡Real

Waaaaaay down in the [discussion of types](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference,-9.6.5#types) there is this note:
>Note: Integer and Real are currently the same as Number.

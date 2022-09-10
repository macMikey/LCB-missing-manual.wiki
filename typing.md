LiveCode Builder is a typed language, although typing is completely optional in most places (the only exception being in foreign handler declarations). If a type annotation is not specified it is simply taken to be the most general type optional any (meaning any value, including nothing).

The range of core types is relatively small, comprising the following:

* `nothing`: the single value nothing
* `Boolean`: one of true or false
* `Integer`: any integral numeric value (size limitations apply)
* `Real`: any numeric value (size and accuracy limitations apply)
* `Number`: any integer or real value
* `String`: a sequence of UTF-16 code units
* `Data`: a sequence of bytes
* `List`: a sequence of any values
* `Array`: a mapping from strings to values
* `any`: a value of any type

Additionally, all types can be annotated with optional. An optional annotation means the value may be the original type or nothing.

Note: The current compiler does not do type-checking; all type-checking happens at runtime. However, this is being worked on so there will soon be a compiler which will give you type errors at compile-time.

# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)
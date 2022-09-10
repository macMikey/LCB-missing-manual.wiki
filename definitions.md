```
: ( 'public' | 'private' ) ConstantDefinition
 | ( 'public' | 'private' ) TypeDefinition
 | ( 'public' | 'private' ) HandlerTypeDefinition
 | ( 'public' | 'private' ) VariableDefinition
 | ( 'public' | 'private' ) HandlerDefinition
 | ( 'public' | 'private' ) ForeignHandlerDefinition
 | PropertyDefinition
 | EventDefinition
```

Definitions are what are used to define usable entities in the language. All definitions are named using a unique identifier (so you cannot have two definitions with the same name).

Definitions can be either public or private (the default is private). Public definitions are available when the module is used by another module whereas private definitions can only be used within the module.

Note: Properties and events are, by their nature, always public as they define things which only make sense to access from outside.

Note: When writing a library module, all public handlers are added to bottom of the message path in LiveCode Script.
Constants

## Constant Definition
```
 : 'constant' <Name: Identifier> is <Value: Expression>
```

A constant definition defines a named constant. The value can be any expression which depends on only on constant values to evaluate.

Note: Constants are not currently implemented, although the syntax is recognised.
Types

## Type Definition
```
 : 'type' <Name: Identifier> 'is' <TypeOf: Type>
```

A type definition defines an alias, it names the given type with the given Name, allowing the name to be used instead of the type.

Type
 : <Name: Identifier>
 | 'optional' <Target: Type>
 | 'any'
 | 'nothing'
 | 'Boolean'
 | 'Integer'
 | 'Real'
 | 'Number'
 | 'String'
 | 'Data'
 | 'Array'
 | 'List'
 | 'Pointer'
A type clause describes the kind of value which can be used in a variable or parameter.

If a type is an identifier, then this is taken to be a named type defined in a type definition clause.

An optional type means the value can be either the specified type or nothing. Variables which are of optional type are automatically initial zed to nothing.

The remaining types are as follows:

* `any`: any value
* `Boolean`: a boolean value, either the value true or false.
* `Integer`: any integer number value
* `Real`: any real number value
* `Number`: any number value
* `String`: a sequence of UTF-16 code units
* `Data`: a sequence of bytes
* `Array`: a map from string to any value (i.e. an associative array, just like in LiveCode Script)
* `List`: a sequence of any value
* `nothing`: a single value nothing (this is used to describe handlers with no return value – i.e. void)
* `Pointer`: a low-level pointer (this is used with foreign code interconnect and shouldn’t be generally used).

Note: Integer and Real are currently the same as Number.

Note: In a subsequent update you will be able to specify lists and arrays of fixed types. For example, List of String.

Note: In a subsequent update you will be able to define record types (named collections of values – like structs in C) and handler types (allowing dynamic handler calls through a variable – like function pointers in C).
Handler Types

## Handler Type Definition
```
 : [ 'foreign' ] 'handler' 'type' <Name: Identifier> '(' [ ParameterList ] ')' [ 'returns' <ReturnType: Type> ]
```
A handler type definition defines a type which can hold a handler. Variables of such types can hold handlers (just like function pointers in C) which allows them to be called dynamically.

If the handler type is defined as foreign then automatic bridging to a C function pointer will occur when the type appears as the type of a parameter in a foreign handler definition.

Note: Passing an LCB handler to a foreign function requires creation of a function pointer. The lifetime of the function pointer is the same as the widget or module which created it.
Variables

## Variable Definition
```
 : 'variable' <Name: Identifier> [ 'as' <TypeOf: Type> ]
```
A variable definition defines a module-scope variable. In a widget module, such variables are per-widget (i.e. instance variables). In a library module, there is only a single instance (i.e. a private global variable).

The type specification for the variable is optional, if it is not specified the type of the variable is optional any meaning that it can hold any value, including being nothing.

# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)
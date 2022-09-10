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

## Handler Def

```
 : 'handler' <Name: Identifier> '(' [ ParameterList ] ')' [ 'returns' <ReturnType: Type> ] SEPARATOR
   { Statement }
  'end' 'handler'
```
Handler definitions are used to define functions which can be called from LiveCode Builder code, invoked as a result of events triggering in a widget module, or called from LiveCode Script if public and inside a library module.

There is no distinction between handlers which return a value and ones which do not, apart from the return type. Handlers can be called either in expression context, or in statement context. If a handler which returns no value (it is specified as returns nothing) is called in expression context then its value is nothing.

```
ParameterList
 : { Parameter , ',' }
Parameter
 : ( 'in' | 'out' | 'inout' ) <Name: Identifier> [ 'as' <ParamType: Type>
```
The parameter list describes the parameters which can be passed to the handler. Handlers must be called with the correct number of parameters, using expressions which are appropriate to the mode.

An in parameter means that the value from the caller is copied to the parameter variable in the callee handler.

An out parameter means that no value is copied from the caller, and the value on exit of the callee handler is copied back to the caller on return.

Note: It is a checked runtime error to return from a handler without ensuring all non-optional ‘out’ parameters have been assigned a value.

An inout parameter means that the value from the caller is copied to the parameter variable in the callee handler on entry, and copied back out again on exit.
The type of parameter is optional, if no type is specified it is taken to be optional any meaning it can be of any type.

Note: Only assignable expressions can be passed as arguments to inout or out parameters. It is a checked compile-time error to pass a non-assignable expression to such a parameter.

## Foreign Handlers
```
ForeignHandlerDefinition
 : 'foreign' 'handler' <Name: Identifier> '(' [ ParameterList ] ')' [ 'returns' <ReturnType: Type> ) ] 'binds' 'to' <Binding: String>

ForeignType
 : Type
 | 'CBool'
 | 'CInt'
 | 'CUInt'
 | 'CFloat' 
 | 'CDouble'
```
 A foreign handler definition binds an identifier to a handler defined in foreign code.
Foreign handler definitions can contain more types in their parameters than elsewhere – those specified in the ForeignType clause. These allow low-level types to be specified making it easier to interoperate.

Foreign types map to high-level types as follows:

* `bool`: maps to boolean
* `int` and `uint`: map to integer (number)
* `float` and `double`: map to real (number)
This mapping means that a foreign handler with a bool parameter say, will accept a boolean from LiveCode Builder code when called.

At present, only C binding is allowed and follow these rules:

* `any` type passes an MCValueRef
* `nothing` type passes as the null pointer
* `Boolean` type passes an MCBooleanRef
* `Integer` type passes an MCNumberRef
* `Real` type passes an MCNumberRef
* `Number` type passes an MCNumberRef
* `String` type passes an MCStringRef
* `Data` type passes an MCDataRef
* `Array` type passes an MCArrayRef
* `List` type passes an MCProperListRef
* `Pointer` type passes a void *
* `CBool` type passes a bool (i.e. an int – pre-C99).
* `CInt` type passes an int
* `CUInt` type passes an unsigned int
* `CFloat` type passes a float
* `CDouble` type passes a double

Modes map as follows:
* `in` mode is just pass by value
* `out` mode passes a pointer to a variable of one of the above types, the variable is uninitialized on entry
* `inout` mode passes a pointer to a variable of one of the above types, the variable is initialized to a value on entry

If the return type is of a Ref type, then it must be a copy.

If an out parameter is of a Ref type, then it must be a copy (on exit)

If an inout parameter is of a Ref type, then its existing value must be released, and replaced by a copy (on exit).

The binding string for foreign handlers has the following form:
```
[lang:][library>][class.]function[!calling]
```
Here lang specifies the language (must be ‘c’ at the moment)

Here library specifies the name of the library to bind to (if no library is specified a symbol from the engine executable is assumed).

Here class is currently unused.

Here function specifies the name of the function symbol to bind to (on Windows, the symbol must be unadorned, and so exported from the library by listing it in a DEF module).

Here calling specifies the calling convention which can be one of:

* default
* stdcall
* thiscall
* fastcall
* cdecl
* pascal
* register

All but ‘default’ are Win32-only, and on Win32 ‘default’ maps to ‘cdecl’. If a Win32-only calling convention is specified on a non-Windows platform then it is taken to be ‘default’.

Foreign handler’s bound symbols are resolved on first use and an error is thrown if the symbol cannot be found.

Note: The current foreign handler definition is an initial version, mainly existing to allow binding to implementation of the syntax present in the standard language modules. It will be expanded and improved in a subsequent version to make it very easy to import and use functions (and types) from other languages including Objective-C (on Mac and iOS) and Java (on Android).
Properties

## Property
```
 : 'property' <Name: Identifier> 'get' <Getter: Identifier> [ 'set' <Setter: Identifier> ]
```
Property definitions can only appear in widget modules. They define a property which can be accessed from LiveCode Script in the usual way (e.g. the myProperty of widget 1).

Both getter and setter clauses can use either a variable or handler identifier. If a variable identifier is used, then the property value is fetched (and stored) from that variable. If a handler identifier is used then a handler is called instead.

A getter handler must take no arguments and return a value. A setter handler must take a single argument and return no value.

The set clause is optional. If it is not present then the property is read-only.

## Events
```
 : 'event' <Name: Identifier> '(' [ ParameterList ] ')' [ 'as' <ReturnType: Type> ]
```
Event definitions define a callable handler which calls back to the environment.

Note: Whilst events can be defined they currently cannot be used. To send a message to the LiveCode Script environment use thedispatch command which allows sending messages to arbitrary LiveCode Script objects.

# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)
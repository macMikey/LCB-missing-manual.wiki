```
Statement
 : VariableStatement
 | IfStatement
 | RepeatStatement
 | ThrowStatement
 | ReturnStatement
 | PutStatement
 | SetStatement
 | GetStatement
 | CallStatement
```
There are a number of built-in statements which define control flow, variables, and basic variable transfer. The remaining syntax for statement is defined in auxiliary modules.

## Variable Statements
```
VariableStatement
 : 'variable' <Name: Identifier> [ 'as' <TypeOf: Type> ]
```
A variable statement defines a handler-scope variable. Such variables can be used after the variable statement, but not before.

Note: Variables are currently not block-scoped, they are defined from the point of declaration to the end of the handler – this might change in a subsequent revision.
Variables are initially undefined and thus cannot be fetched without a runtime error occurring until a value is placed into them. If a variable has been annotated with an optional type, its initial value will be nothing.

Note: It is a checked runtime error to attempt to use a non-optionally typed variable before it has a value.
The type specification for the variable is optional, if it is not specified the type of the variable is optional any meaning that it can hold any value, including being nothing.

## If Statements
```
IfStatement
 : 'if' <Condition: Expression> 'then' SEPARATOR
   { Statement }
 [ { 'else' 'if' <Condition: Expression> 'then' SEPARATOR
     { Statement } ]
 [ 'else' SEPARATOR
     { Statement } ]
 'end' 'if'
```
The if statement enables conditional execution based on the result of an expression which evaluates to a boolean.

Note: It is a checked runtime error to use an expression which does not evaluate to a boolean in any condition expression.

## Repeat Statements
```
RepeatStatement
 : RepeatHeader SEPARATOR
   { Statement }
  'end' 'repeat'
 | 'next' 'repeat'
 | 'exit' 'repeat'

RepeatHeader
 : 'repeat' 'forever'
 | 'repeat' <Count: Expression> 'times'
 | 'repeat' 'while' <Condition: Expression>
 | 'repeat' 'until' <Condition: Expression>
 | 'repeat' 'with' <Counter: Identifier> 'from' <Start: Expression> ( 'up' | 'down' ) 'to' <Finish: Expression> [ 'by' <Step: Expression> 
 | 'repeat' 'for' 'each' <Iterator> 'in' <Container: Expression>
```
 The repeat statements allow iterative execute of a sequence of statements.
The repeat forever form repeats the body continually. To exit the loop, either an error must be thrown, or exit repeat must be executed.

The repeat times form repeats the body Count number times. If Count evaluates to a negative integer, it is taken to be zero.

Note: It is a checked runtime error to use an expression not evaluating to a number as the Count.
The repeat while form repeats the body until the Condition expression evaluates to false.

Note: It is a checked runtime error to use an expression not evaluating to a boolean as the Condition.
The repeat until form repeats the body until the Condition expression evaluates to true.

Note: It is a checked runtime error to use an expression not evaluating to a boolean as the Condition.
The repeat with form repeats the body until the Counter variable reaches or crosses (depending on iteration direction) the value of the Finish expression. The counter variable is adjusted by the value of the Step expression on each iteration. The start, finish and step expressions are evaluated before the loop starts and are not re-evaluated. The Counter variable must be declared before the repeat statement.

Note: It is a checked runtime error to use expressions not evaluating to a number as Start, Finish or Step.
The repeat for each form evaluates the Container expression, and then iterates through it in a custom manner depending on the Iterator syntax. For example:

```
repeat for each char tChar in "abcdef"
 -- do something with tChar
end repeat
```
The next repeat statement terminates the current iteration of the enclosing loop and starts the next iteration of the loop, or exits if currently on the last iteration.

The exit repeat statement terminates the current iteration of the enclosing loop, continuing execution at the statement after the enclosing loop’s end repeat.

## Throw Statements
```
ThrowStatement
 : 'throw' <Error: Expression>
```
The throw statement causes an error to be raised. This causes execution to terminate, and the error is passed back to environment.
The Error expression must be an expression that evaluates to a string.

Note: There is currently no try / catch mechanism in LiveCode Builder, so throwing an error will cause the error to be raised in LiveCode Script in the appropriate context.

## Return Statements
```
ReturnStatement
 : 'return' [ <Value: Expression> ]
```
 The return statement causes execution of the current handler to end, and control return to the caller.
If a Value expression is specified, it is evaluated and returned as the result of the handler call.

Note: It is a checked runtime error for a value returned from a handler to not match the return type of the handler it is in.

## Transfer Statements
```
 PutStatement
 : 'put' <Value: Expression> into <Target: Expression>
```
```
SetStatement
 : 'set' <Target: Expression> 'to' <Value: Expression>
```
 The put and set statements evaluate the Value expression and assign the resulting value to the Target expression.
The target expression must be assignable.

Note: It is a checked runtime error for the source value’s type to not be compatible with the target expression’s type.
```
GetStatement
 : 'get' <Value: Expression>
```
 The get statement evaluates the Value expression and returns it as the result of the statement. The value is subsequently available by usingthe result expression.

## Call Statements
```
CallStatement
 : <Handler: Identifier> '(' [ <Arguments: ExpressionList> ] ')'
```
The call statement executes a handler with the given arguments.

The Handler identifier must be bound to either a handler or foreign handler definition.

The Arguments are evaluated from left to right and passed as parameters to the variable.

Note: It is a checked runtime error for the types of ‘in’ and ‘inout’ arguments to not match the declared types of the handler’s parameters.
Any parameters of ‘out’ type are not evaluated on entry, but assigned to on exit.

Any parameters of ‘inout’ type are evaluated on entry, and assigned on exit.

Note: It is a checked compile-time error to pass non-assignable expressions to parameters which are of either ‘out’ or ‘inout’ type.
The return value of a handler is subsequently available by using the result expression.

Note: All handlers return a value, even if it is nothing. This means that calling a handler will always change the result.

# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)
```
Expression
 : ConstantValueExpression
 | VariableExpression
 | ResultExpression
 | ListExpression
 | ArrayExpression
 | CallExpression
```
 There are a number of expressions which are built-in and allow constant values, access to call results, list construction and calls. The remaining syntax for expressions is defined in auxiliary modules.

## Constant Value Expressions
```
ConstantValueExpression
 : 'nothing'
 | 'true'
 | 'false'
 | INTEGER
 | REAL
 | STRING
```
 Constant value expressions evaluate to the specified constant value.
The nothing expression evaluates to the nothing value and can be assigned to any optional typed variable.

The true and false expressions evaluate to boolean values.

The INTEGER and REAL expressions evaluate to numeric values.

The STRING expression evaluates to a string value.

Constant value expressions are not assignable.

## Variable Expressions
```
VariableExpression
 : <Name: Identifier>
```
Variable expressions evaluate to the value of the specified variable.

Variable expressions are assignable.

## Result Expressions
```
ResultExpression
 : 'the' 'result'
```
The result expression evaluates to the return value of the previous (executed) non-control structure statement.

Result expressions are not assignable.

## List Expressions
```
ListExpression
 : '[' [ <Elements: ExpressionList> ] ']'
```
A list expression evaluates all the elements in the expression list from left to right and constructs a list value with them as elements.

The elements list is optional, so the empty list can be specified as [].

List expressions are not assignable.

## Array Expressions
```
ArrayExpression
 : '{' [ <Contents: ArrayDatumList> ] '}'

ArrayDatumList
 : <Head: ArrayDatum> [ ',' <Tail: ArrayDatumList> ]

ArrayDatum
 : <Key: Expression> ':' <Value: Expression>
```
 An array expression evaluates all of the key and value expressions from left to right, and constructs an Array value as appropriate. Each key expression must evaluate to a String.
The contents are optional, so the empty array can be written as {}.

Array expressions are not assignable.

## Call Expressions
```
CallExpression
 : <Handler: Identifier> '(' [ <Arguments: ExpressionList> ] ')'
```
A call expression executes a handler.

Its use is identical to a call statement, except that the return value of the handler is the value of the expression, rather than being available as the result.

Note: Handlers which return no value (i.e. have nothing as their result type) can still be used in call expressions. In this case the value of the call is nothing.

# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)
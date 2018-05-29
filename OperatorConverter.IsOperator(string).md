Namespace: ConverterClassLibrary

Description: Checks if a input string is an operator.

Parameters | Description
:- | :-
_token_\<string> | input to be examined

Returns | Description
:- | :-
bool | true when _token_ is an operator

Examples: 

```cs
string[] operators = { "+", "-" };
var converter = new OperatorConverter(operators, null);

Console.WriteLine(converter.IsOperator("+")); //true
Console.WriteLine(converter.IsOperator("-")); //true
Console.WriteLine(converter.IsOperator("%")); //false
```
Namespace: ConverterClassLibrary

Description: Checks if an operator is a unary operator.

Parameters | Description
:- | :-
_token_\<string> | input to be examined

Returns | Description
:- | :-
bool | true when _token_ is a unary operator

Examples: 

```cs
string[] operators = { "+", "-", "!" };
var unarys = new HashSet<string>() { "!" };
var converter = new OperatorConverter(operators, unarys);

Console.WriteLine(converter.IsUnary("+")); //false
Console.WriteLine(converter.IsUnary("-")); //false
Console.WriteLine(converter.IsUnary("!")); //true
```
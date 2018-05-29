Namespace: ConverterClassLibrary

Description: Checks if an operator is a binary operator.

Parameters | Description
:- | :-
_token_\<string> | input to be examined

Returns | Description
:- | :-
bool | true when _token_ is a binary operator

Examples: 

```cs
string[] operators = { "+", "-", "!" };
var unarys = new HashSet<string>() { "!" };
var converter = new OperatorConverter(operators, unarys);

Console.WriteLine(converter.IsBinary("+")); //true
Console.WriteLine(converter.IsBinary("-")); //true
Console.WriteLine(converter.IsBinary("!")); //false
```
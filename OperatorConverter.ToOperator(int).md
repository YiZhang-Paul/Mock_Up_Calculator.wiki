Namespace: ConverterClassLibrary

Description: Maps a numeric value to operator.

Parameters | Description
:- | :-
_value_\<int> | value to convert

Returns | Description
:- | :-
string | a valid operator or _null_ when invalid value is passed

Examples: 

```cs
string[] operators = { "+", "-", "!" };
var converter = new OperatorConverter(operators, null);

Console.WriteLine(converter.ToOperator(0)); //"+"
Console.WriteLine(converter.ToOperator(1)); //"-"
Console.WriteLine(converter.ToOperator(2)); //"!"
Console.WriteLine(converter.ToOperator(3)); //null
```
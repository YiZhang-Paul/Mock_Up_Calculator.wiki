Namespace: FormatterClassLibrary

Description: Format a number represented as string to include thousands separators.

Parameters | Usage
:- | :-
_number_\<string> | number to be formatted, represented as string 

Returns | Description
:- | :-
string | formatted number 

Exceptions | Description
:- | :-
ArgumentNullException | _number_ is null
FormatException | _number_ is empty or does not represent valid number
OverflowException | _number_ is larger than decimal.MaxValue

Examples: 

```cs
var formatter = new NumberFormatter();

Console.WriteLine(formatter.Format("100"));          //100
Console.WriteLine(formatter.Format("1000"));         //1,000
Console.WriteLine(formatter.Format("1000000"));      //1,000,000
Console.WriteLine(formatter.Format("-1000000.999")); //-1,000,000.999
```
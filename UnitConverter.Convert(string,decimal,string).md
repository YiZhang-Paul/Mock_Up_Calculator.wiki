Namespace: ConverterClassLibrary

Description: Converts one unit with given value to another unit.

Parameters | Description
:- | :-
_current_\<string> | current measuring unit
_value_\<decimal> | value in current measuring unit
_target_\<string> | target measuring unit of conversion

Returns | Description
:- | :-
decimal | value in target measuring unit after conversion

Examples: 

```cs
//needs concrete implementation in sub-classes
Console.WriteLine(converter.Convert("Hours", 8, "Minutes"));    //480
Console.WriteLine(converter.Convert("Gradians", 5, "Radians")); //0.0785
```
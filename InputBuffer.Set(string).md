Namespace: UtilityClassLibrary

Description: Overwrites buffer content.

Parameters | Description
:- | :-
_input_\<string> | new content to override

Returns | Description
:- | :-
void | this method does not return anything

Examples: 

```cs
var buffer = new InputBuffer();

buffer.Add("9");   //now contains "9"
buffer.Set("888"); //now contains "888"
```
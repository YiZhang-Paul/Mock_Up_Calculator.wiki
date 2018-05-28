Namespace: UtilityClassLibrary

Description: Enables specified button control.

Parameters | Description
:- | :-
_button_\<Button> | button control to enable

Returns | Description
:- | :-
void | this method does not return anything

Examples: 

```cs
var tracker = new ButtonTracker();
var button = new Button();

tracker.Enable(button);

Console.WriteLine(tracker.IsDisabled(button)); //false
```
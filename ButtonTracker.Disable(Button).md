Namespace: UtilityClassLibrary

Description: Disables specified button control.

Parameters | Description
:- | :-
_button_\<Button> | button control to disable

Returns | Description
:- | :-
void | this method does not return anything

Examples: 

```cs
var tracker = new ButtonTracker();
var button = new Button();

tracker.Disable(button);

Console.WriteLine(tracker.IsDisabled(button)); //true
```
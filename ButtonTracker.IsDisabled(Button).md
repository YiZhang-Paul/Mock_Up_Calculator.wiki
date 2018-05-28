Namespace: UtilityClassLibrary

Description: Checks if specified button control is disabled.

Parameters | Description
:- | :-
_button_\<Button> | button control to be examined

Returns | Description
:- | :-
bool | true when _button_ is disabled

Examples: 

```cs
var tracker = new ButtonTracker();
var enabledButton = new Button();
var disabledButton = new Button();

tracker.Enable(enabledButton);
tracker.Disable(disabledButton);

Console.WriteLine(tracker.IsDisabled(enabledButton));  //false
Console.WriteLine(tracker.IsDisabled(disabledButton)); //true
```
Namespace: UserControlClassLibrary  
Extends: [Keypad](Keypad)  
Implements: [IScientificKeypad](IScientificKeypad)

Description: Scientific calculator keypad.

**Constructors** | Usage
:- | :-
ScientificKeypad() | Initializes an instance of ScientificKeypad class
[ScientificKeypad(IHelper, IButtonTracker)](ScientificKeypad(IHelper,IButtonTracker)) | Initializes an instance of ScientificKeypad class with injected services

**Events** | Usage
:- | :-
OnAngularUnitToggle(object, EventArgs) | when angular unit is toggled
OnButtonMouseClick(object, EventArgs) _(inherited)_ | when key pad button is clicked
OnButtonMouseEnter(object, EventArgs) _(inherited)_ | when mouse pointer enters key pad button
OnButtonMouseLeave(object, EventArgs) _(inherited)_ | when mouse pointer leaves key pad button
OnEngineeringModeToggle(object, EventArgs) | when engineering display mode is toggled
OnKeypadEnable(object, EventArgs) _(inherited)_ | when key pad is enabled
OnMemoryAdd(object, EventArgs) _(inherited)_ | when specified value in calculator memory is increased
OnMemoryClear(object, EventArgs) _(inherited)_ | when calculator memory is cleared
OnMemoryRecall(object, EventArgs) _(inherited)_ | when most recent value stored in calculator memory is set to input buffer
OnMemoryStore(object, EventArgs) _(inherited)_ | when value is stored in calculator memory
OnMemorySubtract(object, EventArgs) _(inherited)_ | when specified value in calculator memory is decreased
OnMemoryToggle(object, EventArgs) _(inherited)_ | when memory panel is toggled (extended/shrunken)

**Properties** | Usage
:- | :-
[AngularUnit\<int>](ScientificKeypad.AngularUnit) | get current angular unit
EngineeringMode\<bool> | indicate engineering display mode is on
[ExtraKeysSuspended\<bool>](Keypad.ExtraKeysSuspended) _(inherited)_ | indicate if extra keys are disabled
[HasMemory\<bool>](Keypad.HasMemory) _(inherited)_ | indicate if calculator memory is empty
[IsDisabled\<bool>](Keypad.IsDisabled) _(inherited)_ | indicate if key pad is disabled
[MainAreaHeight\<int>](Keypad.MainAreaHeight) _(inherited)_ | get main key pad area height

**Methods** | Usage
:- | :-
DisableAllKeys() _(inherited)_ | disable all keys on key pad
EnableAllKeys() _(inherited)_ | enable all keys on key pad
[EnableValidKeys()](Keypad.EnableValidKeys()) _(inherited)_ | enable all keys with the exception of memory keys when calculator memory is empty
[LeaveBasicKeysOn()](Keypad.LeaveBasicKeysOn()) _(inherited)_ | disable all keys with the exception of basic keys
[LeaveMemoryKeyOn()](Keypad.LeaveMemoryKeyOn()) _(inherited)_ | disable all keys with the exception of memory toggle key
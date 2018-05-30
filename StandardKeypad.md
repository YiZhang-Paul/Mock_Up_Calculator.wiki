Namespace: UserControlClassLibrary  
Extends: [Keypad](Keypad)

Description: Standard calculator keypad.

**Constructors** | Usage
:- | :-
StandardKeypad() | Initializes an instance of StandardKeypad class
StandardKeypad([IHelper](IHelper)) | Initializes an instance of StandardKeypad class with injected services

**Events** | Usage
:- | :-
OnButtonMouseClick(object, EventArgs) _(inherited)_ | when key pad button is clicked
OnButtonMouseEnter(object, EventArgs) _(inherited)_ | when mouse pointer enters key pad button
OnButtonMouseLeave(object, EventArgs) _(inherited)_ | when mouse pointer leaves key pad button
OnKeypadEnable(object, EventArgs) _(inherited)_ | when key pad is enabled
OnMemoryAdd(object, EventArgs) _(inherited)_ | when specified value in calculator memory is increased
OnMemoryClear(object, EventArgs) _(inherited)_ | when calculator memory is cleared
OnMemoryRecall(object, EventArgs) _(inherited)_ | when most recent value stored in calculator memory is set to input buffer
OnMemoryStore(object, EventArgs) _(inherited)_ | when value is stored in calculator memory
OnMemorySubtract(object, EventArgs) _(inherited)_ | when specified value in calculator memory is decreased
OnMemoryToggle(object, EventArgs) _(inherited)_ | when memory panel is toggled (extended/shrunken)

**Properties** | Usage
:- | :-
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
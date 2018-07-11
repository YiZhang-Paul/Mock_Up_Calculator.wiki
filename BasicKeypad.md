Namespace: UserControlClassLibrary  
Extends: [Keypad](Keypad)

Description: Basic numeric keypad.

**Constructors** | Usage
:- | :-
BasicKeypad() | Initializes an instance of BasicKeypad class
BasicKeypad([IHelper](IHelper)) | Initializes an instance of BasicKeypad class with injected services

**Events** | Usage
:- | :-
OnButtonMouseClick(object, EventArgs) _(inherited)_ | when key pad button is clicked
OnButtonMouseEnter(object, EventArgs) _(inherited)_ | when mouse pointer enters key pad button
OnButtonMouseLeave(object, EventArgs) _(inherited)_ | when mouse pointer leaves key pad button

**Methods** | Usage
:- | :-
DisableAllKeys() _(inherited)_ | disable all keys on key pad
EnableAllKeys() _(inherited)_ | enable all keys on key pad
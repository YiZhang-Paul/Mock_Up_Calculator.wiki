Namespace: UserControlClassLibrary  
Extends: [ExpandablePanel](ExpandablePanel)

Description: Expandable panel that can display information.

**Constructors** | Usage
:- | :-
ItemDisplayPanel() | Initializes an instance of ItemDisplayPanel class
ItemDisplayPanel([IHelper](IHelper)) | Initializes an instance of ItemDisplayPanel class with injected services

**Events** | Usage
:- | :-
OnExtended(object, EventArgs) _(inherited)_ | when panel is **fully** extended
OnShrunken(object, EventArgs) _(inherited)_ | when panel is **fully** shrunken
OnClear(object, EventArgs) _(inherited)_ | when items on panel are cleared

**Properties** | Usage
:- | :-
ItemPointer\<int> | current focused item on panel
Items\<T[]> | all items on panel

**Methods** | Usage
:- | :-
ClearMessage() _(inherited)_ | clear text message on panel
ClearPanel() | clear all items on panel
[Extend(int)](ExpandablePanel.Extend(int)) _(inherited)_ | extend panel to target height
ResetPointer() | reset pointer back to 0
ScrollPanel(object, MouseEventArgs) | scroll panel up/down
Shrink() _(inherited)_ | shrink panel
[ShowMessage(string)](ExpandablePanel.ShowMessage(string)) _(inherited)_ | display text message on panel
Namespace: UserControlClassLibrary  
Extends: [UserControl](https://msdn.microsoft.com/en-us/library/system.windows.controls.usercontrol(v=vs.110).aspx)  
Implements: [IExpandable](IExpandable), [IDisplayPanel](IDisplayPanel)

Description: Panel that can extend/shrink on vertical direction.

**Constructors** | Usage
:- | :-
ExpandablePanel() | Initializes an instance of ExpandablePanel class
ExpandablePanel([IHelper](IHelper)) | Initializes an instance of ExpandablePanel class with injected services

**Events** | Usage
:- | :-
OnExtended(object, EventArgs) | when panel is **fully** extended
OnShrunken(object, EventArgs) | when panel is **fully** shrunken
OnClear(object, EventArgs) | when items on panel are cleared

**Methods** | Usage
:- | :-
[Extend(int)](ExpandablePanel.Extend(int)) | extend panel to target height
Shrink() | shrink panel
[ShowMessage(string)](ExpandablePanel.ShowMessage(string)) | display text message on panel
ClearMessage() | clear text message on panel
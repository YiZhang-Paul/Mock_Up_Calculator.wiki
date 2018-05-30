Namespace: UserControlClassLibrary  
Extends: [UserControl](https://msdn.microsoft.com/en-us/library/system.windows.controls.usercontrol(v=vs.110).aspx)  
Implements: [ISidePanel](ISidePanel)

Description: Side bar with menu options.

**Constructors** | Usage
:- | :-
SidePanel() | Initializes an instance of SidePanel class
SidePanel([IHelper](IHelper)) | Initializes an instance of SidePanel class with injected services

**Events** | Usage
:- | :-
OnExtended(object, EventArgs) | when panel is **fully** extended
OnShrunken(object, EventArgs) | when panel is **fully** shrunken
OnSelect(object, EventArgs) | when menu option is selected

**Properties** | Usage
:- | :-
Selected\<string> | get selected menu option name

**Methods** | Usage
:- | :-
AdjustSize() | adjust size of side panel to fit parent control
[Extend(int)](SidePanel.Extend(int)) | extend side panel to target width
[ShowMenu(List\<string[]>, string)](SidePanel.ShowMenu(List<string[]>,string)) | display menu options
Shrink() | shrink panel
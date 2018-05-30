Namespace: UserControlClassLibrary  
Extends: [ItemDisplayPanel\<decimal>](ItemDisplayPanel<T>)  
Implements: [IMemoryItemDisplay](IMemoryItemDisplay)

Description: Displays all available memory items.

**Constructors** | Usage
:- | :-
MemoryPanel() | Initializes an instance of MemoryPanel class
[MemoryPanel(IFormatter)](MemoryPanel(IFormatter)) | Initializes an instance of MemoryPanel class with injected services

**Events** | Usage
:- | :-
OnExtended(object, EventArgs) _(inherited)_ | when panel is **fully** extended
OnMemoryDelete(object, EventArgs) | when memory item is deleted
OnMemoryMinus(object, EventArgs) | when subtracting from memory value
OnMemoryPlus(object, EventArgs) | when adding to memory value
OnMemorySelect(object, EventArgs) | when memory item is selected
OnShrunken(object, EventArgs) _(inherited)_ | when panel is **fully** shrunken
OnClear(object, EventArgs) _(inherited)_ | when items on panel are cleared

**Properties** | Usage
:- | :-
ItemPointer\<int> _(inherited)_ | current focused item on panel
Items\<T[]> _(inherited)_ | all items on panel

**Methods** | Usage
:- | :-
ClearItems() | clear all items on panel
ClearMessage() _(inherited)_ | clear text message on panel
[Extend(int)](ExpandablePanel.Extend(int)) _(inherited)_ | extend panel to target height
[RefreshItems(decimal[])](MemoryPanel.RefreshItems(decimal[])) | refresh panel items
ResetPointer() _(inherited)_ | reset pointer back to 0
ScrollPanel(object, MouseEventArgs) _(inherited)_ | scroll panel up/down
Shrink() _(inherited)_ | shrink panel
[ShowItems(decimal[])](MemoryPanel.ShowItems(decimal[])) | display items on panel
[ShowMessage(string)](ExpandablePanel.ShowMessage(string)) _(inherited)_ | display text message on panel
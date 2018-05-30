Namespace: UserControlClassLibrary  
Extends: [ItemDisplayPanel<Tuple\<string, decimal>>](ItemDisplayPanel<T>)  
Implements: [IHistoryItemDisplay](IHistoryItemDisplay)

Description: Displays all available history items.

**Constructors** | Usage
:- | :-
HistoryPanel() | Initializes an instance of HistoryPanel class
[HistoryPanel(IFormatter, IFormatter)](HistoryPanel(IFormatter,IFormatter)) | Initializes an instance of HistoryPanel class with injected services

**Events** | Usage
:- | :-
OnExtended(object, EventArgs) _(inherited)_ | when panel is **fully** extended
OnHistorySelect(object, EventArgs) | when history item is selected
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
[RefreshItems(Tuple\<string, decimal>[])](HistoryPanel.RefreshItems(Tuple<string,decimal>[])) | refresh panel items
ResetPointer() _(inherited)_ | reset pointer back to 0
ScrollPanel(object, MouseEventArgs) _(inherited)_ | scroll panel up/down
Shrink() _(inherited)_ | shrink panel
[ShowItems(Tuple\<string, decimal>[])](HistoryPanel.ShowItems(Tuple<string,decimal>[])) | display items on panel
[ShowMessage(string)](ExpandablePanel.ShowMessage(string)) _(inherited)_ | display text message on panel
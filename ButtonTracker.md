Namespace: UtilityClassLibrary  
Implements: [IButtonTracker](IButtonTracker)

Description: Track button control's status (enabled/disabled);

**Constructors** | Usage
:- | :-
ButtonTracker() | Initializes an instance of ButtonTracker class

**Methods** | Usage
:- | :-
[IsDisabled(Button)](ButtonTracker.IsDisabled(Button)) | check if a button is disabled
[Disable(Button)](ButtonTracker.Disable(Button)) | disable specified button
[Enable(Button)](ButtonTracker.Enable(Button)) | enable specified button

Remarks:

The button's status stored in the tracker is **NOT** the same as "[Enabled][Enabled Property]" property of button control; the purpose of the tracker is to allow the client to customize the behavior of a "disabled" button without actually setting the "Enabled" property to false (for instance, one can not modify a button control's appearance once the "Enabled" property is set to false).

[Enabled Property]: https://msdn.microsoft.com/en-us/library/system.windows.forms.control.enabled(v=vs.110).aspx
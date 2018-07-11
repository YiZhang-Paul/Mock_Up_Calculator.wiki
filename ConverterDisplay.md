Namespace: UserControlClassLibrary  
Extends: [UserControl](https://msdn.microsoft.com/en-us/library/system.windows.controls.usercontrol(v=vs.110).aspx)  
Implements: [IConverterDisplay](IConverterDisplay)

Description: Converter output display.

**Constructors** | Usage
:- | :-
ConverterDisplay() | Initializes an instance of ConverterDisplay class

**Events** | Usage
:- | :-
OnUnitChange(object, EventArgs) | when measuring unit in drop-down list is changed

**Properties** | Usage
:- | :-
InputUnit\<string> | current measuring unit to be converted
InputValue\<string> | value in current measuring unit
MainOutputUnit\<string> | target measuring unit for conversion
MainOutputValue\<string> | value after conversion
ExtraOutputLabels\<Label[]> | label control holding extra conversion results

**Methods** | Usage
:- | :-
Clear() | clear all displayed content
PopulateOptions(string[]) | populate drop-down list with all supported measuring units
DisplayInput(string, [IFormatter](IFormatter)) | display user input
DisplayMainOutput(string, [IFormatter](IFormatter)) | display conversion result
DisplayExtraOutputs(Tuple<string, string>[], [IFormatter](IFormatter)) | display additional conversion results if applicable
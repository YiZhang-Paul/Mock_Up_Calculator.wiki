Namespace: UserControlClassLibrary  
Extends: [UserControl](https://msdn.microsoft.com/en-us/library/system.windows.controls.usercontrol(v=vs.110).aspx)  
Implements: [ICalculatorDisplay](ICalculatorDisplay)

Description: Basic calculator/converter output display.

**Constructors** | Usage
:- | :-
StandardDisplay() | Initializes an instance of StandardDisplay class

**Properties** | Usage
:- | :-
RecentValue\<decimal> | get most recently displayed calculation result
Expression\<string> | get expression current stored in calculator
Input\<string> | get content int calculator input buffer

**Methods** | Usage
:- | :-
Clear() | clear all displayed content
[DisplayError(string)](StandardDisplay.DisplayError(string)) | display error message
[DisplayExpression(string, IFormatter)](StandardDisplay.DisplayExpression(string,IFormatter)) | display expression stored in calculator
[DisplayResult(string, IFormatter)](StandardDisplay.DisplayResult(string,IFormatter)) | display calculation value
[RefreshDisplay(IFormatter)](StandardDisplay.RefreshDisplay(IFormatter)) | refresh display
Namespace: UserControlClassLibrary  
Extends: [ConverterDisplay](ConverterDisplay)

Description: Currency converter output display.

**Constructors** | Usage
:- | :-
CurrencyConverterDisplay([ICurrencyCodeConverter](ICurrencyCodeConverter)) | Initializes an instance of CurrencyConverterDisplay class with injected service

**Events** | Usage
:- | :-
OnUnitChange(object, EventArgs) _(inherited)_ | when currency unit in drop-down list is changed

**Properties** | Usage
:- | :-
InputUnit\<string> _(overridden)_ | current currency unit to be converted
InputValue\<string> _(inherited)_ | value in current currency unit
MainOutputUnit\<string> _(overridden)_ | target currency unit for conversion
MainOutputValue\<string> _(inherited)_ | value after conversion
ExtraOutputLabels\<Label[]> _(inherited)_ | label control holding extra conversion results

**Methods** | Usage
:- | :-
Clear() _(inherited)_ | clear all displayed content
PopulateOptions(string[]) _(overridden)_ | populate drop-down list with all supported currency unit
DisplayInput(string, [IFormatter](IFormatter)) _(overridden)_ | display user input
DisplayMainOutput(string, [IFormatter](IFormatter)) _(overridden)_ | display conversion result
DisplayExtraOutputs(Tuple<string, string>[], [IFormatter](IFormatter)) _(overridden)_ | display additional conversion results if applicable
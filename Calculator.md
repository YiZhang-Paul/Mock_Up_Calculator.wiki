Namespace: CalculatorClassLibrary  
Implements: [ICalculator](ICalculator)

Description: Abstract base class of all calculators.

**Constructors** | Usage
:- | :-
[Calculator(IInputBuffer)](Calculator(IInputBuffer)) | Initializes an implementation of Calculator abstract class with injected services

**Properties** | Usage
:- | :-
[Input\<string>](Calculator.Input) | get data held in calculator input buffer

**Methods** | Usage
:- | :-
[Add(decimal)](Calculator.Add(decimal)) | add input to calculator input buffer
[Add(string)](Calculator.Add(string)) | add input to calculator input buffer
[Clear()](Calculator.Clear()) | clear all input and expressions in calculator
Evaluate() | evaluate current expressions/input stored in calculator
[Undo()](Calculator.Undo()) | revoke the most recent modification to calculator input buffer

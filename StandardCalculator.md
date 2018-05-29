Namespace: CalculatorClassLibrary  
Extends: [Calculator](Calculator)  
Implements: [IStandardCalculator](IStandardCalculator)

Description: Standard calculator type.

**Constructors** | Usage
:- | :-
[StandardCalculator(IInputBuffer, IOperatorLookup, IUnitConverter, IOperatorConverter, IExpressionBuilder, IExpressionParser, IEvaluate, IMemoryStorage)](StandardCalculator(IInputBuffer,IOperatorLookup,IUnitConverter,IOperatorConverter,IExpressionBuilder,IExpressionParser,IEvaluate,IMemoryStorage)) | Initializes an instance of StandardCalculator class with injected services

**Properties** | Usage
:- | :-
[Expression\<string>](StandardCalculator.Expression) | get current expression held in calculator
[Input\<string>](Calculator.Input) _(Inherited)_ | get data held in calculator input buffer
[LastResult\<decimal>](StandardCalculator.LastResult) | get most recent calculation result
[MemoryValues\<decimal[]>](StandardCalculator.MemoryValues) | get a copy of all stored memory values

**Methods** | Usage
:- | :-
[Add(decimal)](Calculator.Add(decimal)) _(Inherited)_ | add input to calculator input buffer
[Add(string)](Calculator.Add(string)) _(Inherited)_ | add input to calculator input buffer
[Clear()](Calculator.Clear()) _(Inherited)_ | clear all input and expressions in calculator
[ClearInput()](StandardCalculator.ClearInput()) | clear the content of calculator input buffer
[Evaluate()](StandardCalculator.Evaluate()) | evaluate current expressions/input stored in calculator
[IsSpecialKey(string)](StandardCalculator.IsSpecialKey(string)) | check if specified input key is a special key
[MemoryClear()](StandardCalculator.MemoryClear()) | clear all values in memory
[MemoryMinus(int, decimal)](StandardCalculator.MemoryMinus(int,decimal)) | subtract arbitrary value from memory value at specified index
[MemoryPlus(int, decimal)](StandardCalculator.MemoryPlus(int,decimal)) | add arbitrary value to memory value at specified index
[MemoryRecall()](StandardCalculator.MemoryRecall()) | overwrite input buffer content to most recent memory value
[MemoryRemove(int)](StandardCalculator.MemoryRemove(int)) | remove value in memory at specified index
[MemoryRetrieve(int)](StandardCalculator.MemoryRetrieve(int)) | retrieve value in memory at specified index
[MemoryStore(decimal)](StandardCalculator.MemoryStore(decimal)) | store value in memory
[Undo()](Calculator.Undo()) _(Inherited)_ | revoke the most recent modification to calculator input buffer
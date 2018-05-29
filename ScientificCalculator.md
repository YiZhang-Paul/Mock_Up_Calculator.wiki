Namespace: CalculatorClassLibrary  
Extends: [StandardCalculator](StandardCalculator)  
Implements: [IScientificCalculator](IScientificCalculator)

Description: Scientific calculator type.

**Constructors** | Usage
:- | :-
[ScientificCalculator(IInputBuffer, IOperatorLookup, IUnitConverter, IOperatorConverter, IExpressionBuilder, IExpressionParser, IEvaluate, IMemoryStorage)](ScientificCalculator(IInputBuffer,IOperatorLookup,IUnitConverter,IOperatorConverter,IExpressionBuilder,IExpressionParser,IEvaluate,IMemoryStorage)) | Initializes an instance of ScientificCalculator class with injected services

**Properties** | Usage
:- | :-
[AngularUnit\<int>](ScientificCalculator.AngularUnit) | get current angular unit used by calculator
[Expression\<string>](StandardCalculator.Expression) _(Inherited)_ | get current expression held in calculator
[Input\<string>](Calculator.Input) _(Inherited)_ | get data held in calculator input buffer
[LastResult\<decimal>](StandardCalculator.LastResult) _(Inherited)_ | get most recent calculation result
[MemoryValues\<decimal[]>](StandardCalculator.MemoryValues) _(Inherited)_ | get a copy of all stored memory values

**Methods** | Usage
:- | :-
[Add(decimal)](Calculator.Add(decimal)) _(Inherited)_ | add input to calculator input buffer
[Add(string)](Calculator.Add(string)) _(Inherited)_ | add input to calculator input buffer
[ChangeAngularUnit()](ScientificCalculator.ChangeAngularUnit()) | rotate between supported angular units
[CheckTrigonometricKey(string)](ScientificCalculator.CheckTrigonometricKey(string)) | check format of trigonometric operator base on current angular unit
[Clear()](Calculator.Clear()) _(Inherited)_ | clear all input and expressions in calculator
[ClearInput()](StandardCalculator.ClearInput()) _(Inherited)_ | clear the content of calculator input buffer
[Evaluate()](StandardCalculator.Evaluate()) _(Inherited)_ | evaluate current expressions/input stored in calculator
[IsSpecialKey(string)](StandardCalculator.IsSpecialKey(string)) _(Inherited)_ | check if specified input key is a special key
[MemoryClear()](StandardCalculator.MemoryClear()) _(Inherited)_ | clear all values in memory
[MemoryMinus(int, decimal)](StandardCalculator.MemoryMinus(int,decimal)) _(Inherited)_ | subtract arbitrary value from memory value at specified index
[MemoryPlus(int, decimal)](StandardCalculator.MemoryPlus(int,decimal)) _(Inherited)_ | add arbitrary value to memory value at specified index
[MemoryRecall()](StandardCalculator.MemoryRecall()) _(Inherited)_ | overwrite input buffer content to most recent memory value
[MemoryRemove(int)](StandardCalculator.MemoryRemove(int)) _(Inherited)_ | remove value in memory at specified index
[MemoryRetrieve(int)](StandardCalculator.MemoryRetrieve(int)) _(Inherited)_ | retrieve value in memory at specified index
[MemoryStore(decimal)](StandardCalculator.MemoryStore(decimal)) _(Inherited)_ | store value in memory
[Undo()](Calculator.Undo()) _(Inherited)_ | revoke the most recent modification to calculator input buffer
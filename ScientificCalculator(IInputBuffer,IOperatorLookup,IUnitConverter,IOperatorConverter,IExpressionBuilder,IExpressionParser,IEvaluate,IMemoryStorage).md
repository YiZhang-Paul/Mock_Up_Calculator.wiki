Namespace: CalculatorClassLibrary

Description: Initializes an instance of ScientificCalculator class with injected services.

Parameters | Description
:- | :-
_buffer_\<[IInputBuffer](IInputBuffer)> | input buffer to hold all input data
_lookup_\<[IOperatorLookup](IOperatorLookup)> | lookup table of arithmetic operators
_unitConverter_\<[IUnitConverter](IUnitConverter)> | unit conversion service provider
_operatorConverter_\<[IOperatorConverter](IOperatorConverter)> | operator converter
_builder_\<[IExpressionBuilder](IExpressionBuilder)> | build math expression to work with a parser
_parser_\<[IExpressionParser](IExpressionParser)> | parse provided expression to a specific data structure
_evaluator_\<[IEvaluate](IEvaluate)> | evaluate math expression
_memory_\<[IMemoryStorage](IMemoryStorage)> | store memory values

Remarks:

The constructor is mainly used by a service provider/getter object that manages all application resources during runtime.
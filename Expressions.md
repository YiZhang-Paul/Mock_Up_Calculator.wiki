Classes in Expressions Class Library handle the core functionality of calculators - to calculate. These classes receive input data, transform data into expressions, and compute result base on the expressions.

Name | Type | Description
:- | :- | :-
[INode](INode "INode Interface") | Interface | node interface
[IExpressionBuilder](IExpressionBuilder "IExpressionBuilder Interface") | Interface | expression builder interface
[IExpressionParser](IExpressionParser "IExpressionParser Interface") | Interface | expression parser interface
[IEvaluate](IEvaluate "IEvaluate Interface") | Interface | evaluator interface
[IOperatorLookup](IOperatorLookup "IOperatorLookup Interface") | Interface | operator lookup interface
[IParenthesize](IParenthesize "IParenthesize Interface") | Interface | parenthesizer interface
[Node](Node "Node") | Class | parse tree node
[ExpressionBuilder](ExpressionBuilder "Expression Builder") | Class | building up math expressions
[ExpressionParser](ExpressionParser "Expression Parser") | Class | parse expressions into parse tree
[Evaluator](Evaluator "Evaluator") | Class | evaluate parse tree to get result
[OperatorLookup](OperatorLookup "Operator Lookup") | Class | provides operators lookup service
[Parenthesizer](Parenthesizer "Parenthesizer") | Class | parenthesize expressions for parsing
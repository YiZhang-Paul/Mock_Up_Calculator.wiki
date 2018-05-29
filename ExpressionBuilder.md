Namespace: ExpressionsClassLibrary  
Implements: [IExpressionBuilder](IExpressionBuilder)

Description: Builds up math expressions with given input stream.

**Constructors** | Usage
:- | :-
[ExpressionBuilder(IParenthesize)](ExpressionBuilder(IParenthesize)) | Initializes an instance of ExpressionBuilder class with injected services
[ExpressionBuilder(IParenthesize, string, int)](ExpressionBuilder(IParenthesize,string,int)) | Initializes an instance of ExpressionBuilder class with injected services and a predefined expression

**Properties** | Usage
:- | :-
Expression\<string> | current expression stored in builder

**Methods** | Usage
:- | :-
Clear() | erase expression stored in builder
[Undo()](ExpressionBuilder.Undo()) | revoke most recent input fed into builder
[CanAddValue()](ExpressionBuilder.CanAddValue()) | check if builder can take a numeric value as the next input
[AddValue(decimal)](ExpressionBuilder.AddValue(decimal)) | feed a numeric value to builder
[AddUnary(string)](ExpressionBuilder.AddUnary(string)) | feed a unary operator to builder
[AddBinary(string)](ExpressionBuilder.AddBinary(string)) | feed a binary operator to builder
[AddParentheses(string)](ExpressionBuilder.AddParentheses(string)) | feed a parentheses to builder
[Build()](ExpressionBuilder.Build()) | build a fully parenthesized expression
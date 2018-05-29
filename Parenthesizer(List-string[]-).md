Namespace: ExpressionsClassLibrary

Description: Initializes an instance of Parenthesizer class with injected services.

Parameters | Description
:- | :-
_operators_\<List\<string[]>> | all operators that will be recognized by parenthesizer, grouped by operator precedence in descending order. 

Remarks:

Operators passed into this constructor must strictly grouped by their precedence in order for the parenthesizer to work properly.
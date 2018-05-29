Namespace: ExpressionsClassLibrary  
Implements: [IParenthesize](IParenthesize)

Description: Parenthesizes expressions for parsing. Parenthesizing means wraping **EVERY** operator and its operands with a pair of parentheses; operators with higher precedence take higher priority. For instance, an expression "5 % ( 6 + 7 ) log - 5" will be parenthesized into "( ( 5 % ( ( 6 + 7 ) log ) ) - 5 )".

**Constructors** | Usage
:- | :-
[Parenthesizer(List\<string[]>)](Parenthesizer(List<string[]>)) | Initializes an instance of Parenthesizer class with injected services

**Methods** | Usage
:- | :-
[Parenthesize(string)](Parenthesizer.Parenthesize(string)) | parenthesizes expressions
Namespace: ExpressionsClassLibrary  
Implements: [INode](INode)

Description: Format expressions to human-readable format.

**Constructors** | Usage
:- | :-
Node() | Initializes an instance of Node class
[Node(INode, INode)](Node(INode,INode)) | Initializes an instance of Node class with predefined child nodes

**Properties** | Usage
:- | :-
[IsOperand\<bool>](Node.IsOperand) | check if node contains an operand
Left\<[INode](INode)> | get left child node
Right\<[INode](INode)> | get right child node
Parent\<[INode](INode)> | get parent node
Value\<decimal> | get value held by node

**Methods** | Usage
:- | :-
[AddLeft(INode)](Node.AddLeft(INode)) | add a new left child node
[AddRight(INode)](Node.AddRight(INode)) | add a new right child node
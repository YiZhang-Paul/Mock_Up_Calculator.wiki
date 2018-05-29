Namespace: UtilityClassLibrary  
Implements: [IInputBuffer](IInputBuffer)

Description: Stores input data for future use.

**Constructors** | Usage
:- | :-
InputBuffer() | Initializes an instance of InputBuffer class

**Properties** | Usage
:- | :-
Content\<string> | buffer content represented as string
[IsDecimal\<bool>](InputBuffer.IsDecimal) | indicate if the buffer holds a decimal value
IsEmpty\<bool> | indicate if the buffer is empty
IsNegative\<bool> | indicate if the buffer holds a negative value
Value\<decimal> | numeric value parsed from buffer content

**Methods** | Usage
:- | :-
[Add(string)](InputBuffer.Add(string)) | add input to buffer
[Clear()](InputBuffer.Clear()) | clear buffer content
[Negate()](InputBuffer.Negate()) | negate the value held in buffer 
[Set(string)](InputBuffer.Set(string)) | overwrite buffer content
[Undo()](InputBuffer.Undo()) | revoke most recent buffer modification 

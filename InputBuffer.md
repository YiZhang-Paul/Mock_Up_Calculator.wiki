Namespace: UtilityClassLibrary  
Implements: [IInputBuffer](IInputBuffer)

Description: Stores input data for future use.

**Constructors** | Usage
:- | :-
InputBuffer() | Initializes an instance of InputBuffer class

**Properties** | Usage
:- | :-
Content\<string> | buffer content represented as string
Value\<decimal> | numeric value parsed from buffer content
IsEmpty\<bool> | indicate if the buffer is empty
[IsDecimal\<bool>](InputBuffer.IsDecimal) | indicate if the buffer holds a decimal value
IsNegative\<bool> | indicate if the buffer holds a negative value

**Methods** | Usage
:- | :-
[Clear()](InputBuffer.Clear()) | clear buffer content
[Add(string)](InputBuffer.Add(string)) | add input to buffer
[Set(string)](InputBuffer.Set(string)) | overwrite buffer content
[Undo()](InputBuffer.Undo()) | revoke most recent buffer modification 
[Negate()](InputBuffer.Negate()) | negate the value held in buffer 

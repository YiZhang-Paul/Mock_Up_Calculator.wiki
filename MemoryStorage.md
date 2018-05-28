Namespace: StorageClassLibrary  
Implements: [IMemoryStorage](IMemoryStorage)

Description: Stores, removes and manipulates stored decimal values in calculator memory.

**Constructors** | Usage
:- | :-
MemoryStorage() | Initializes an instance of MemoryStorage class
[MemoryStorage(IEnumerable\<decimal>)](MemoryStorage(IEnumerable<decimal>)) | Initializes an instance of MemoryStorage class with stored data

**Properties** | Usage
:- | :-
Size\<int> | get total number of values currently held in storage
Last\<decimal> | get most recent value stored in storage
[Values\<decimal[]>](MemoryStorage.Values) | get a copy of all values currently held in storage

**Methods** | Usage
:- | :-
Clear() | remove all values held in storage
[Store(decimal)](MemoryStorage.Store(decimal)) | store arbitrary value in storage
[Remove(int)](MemoryStorage.Remove(int)) | remove value at specified index
[Retrieve(int)](MemoryStorage.Retrieve(int)) | get value at specified index
[Plus(int, decimal)](MemoryStorage.Plus(int,decimal)) | add arbitrary value to value at specified index
[Minus(int, decimal)](MemoryStorage.Minus(int,decimal)) | subtract arbitrary value from value at specified index
**Overview**
The C programming language is lacking the reflective capabilities of languages like java which complicates the building of a serialization library.  Although C lacks reflective capabilities it does have pointers which can provide an effective way to map a memory address to a descriptive name.  C++ adds to the language the capability to have polymorphic class, functional overrides and templates.  These capabilities of the language can help get around the lack of reflection.
**Goal**
The goal is to create a C++ SerDe library that can perform loading and unloading of data structures without knowing the actual structure itself.  The library can be built independent of how it is going be used and injected into executable without requiring any compile time information from the program.   The program should be able to define the structures without the need to include any additional information about how the structure serialized.  These two requirements are two sides of the same problem and can be solved by constructing metadata records at compile time to represent the structures at run time.  
The metadata record is composed of a list fields, were each field has the attributes of:  a byte offset, a data type, and text name.   Once this metadata record is constructed it can be passed into the SerDe library along with a pointer to the structure and the data can be processed into/out the structures.

**Classes Definitions*** 
* IType
	Interface class for type definitions.
* Type<T>
	Polymorphic classes based off of the IType interface class.  Used to cast a void  pointer to appropriate data types before pass them along to the SerDe classes.  This is done so that the appropriate overloaded get/set function is called based on the argument signature.
* Field
	Class used to store the name, type and address offset of the data.  The base address (starting address of the structure) for the data is passed in to the member functions get/set.  The address is then incremented by the offset before being passed on to the type's get/set;

* Record 
	Class is immutable.  Holds a list of fields.  The get/set member functions iterate over the fields and call the field's get/set function.
* ISerializer 
	Interface class for implementation of specific serialization.  Defines all of the data types that must be implemented in set functions. The open member function takes the structure as template argument that is expanded to created the meta record and pass it on the the open virtual member function.  The open member must be called before any data is serialized.
* CsvSerializer
	The constructor takes an ostream references to be used as the output stream.  Implementation of set functions. The open member function is used to define the meta record to use for serialization.  The member function set(void *) calls the records set function thus writing all fields in the meta record into a CSV stream.
* IDeSerializer & CsvDeSerializer are the reverse of the ISerializer &CsvSerializer claseses
* MetaData<T>
	Returns a constant reference to a record construct for structure of type T.  It is assume that there exists a function makeRecord that take as arguments a refrence to T and a recerence to a record.  MetaData<T>.record(std:string name)  calls makeRecord and stores the record a local static variable so that on subsequent calls it does not need to can function again but just returns a reference to the local variable.

**Results**
We have decoupled the SerDe library from data structures that is working on via the use of meta records.


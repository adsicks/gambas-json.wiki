## Clear
### Public Sub Clear()

Returns the object to a known state. All working information about the loaded JSON should be cleared with this method. When implementing call this when you are finished with one JSON and before opening the next JSON.

* Clears the internal collection of JSON information.  
* Sets URL to an empty string.  
* Resets all counters. 
* Clears all text buffers.
* Sets type to null.

## GetNameFromPath
### Public Function GetNameFromPath(pKey As String) As Variant

Accepts a Key value as an arguments and returns the JSON name of that key. If it is an object or array token it returns the internal name of the token.

## Open
### Public Function Open() As Integer
  Currently Reads a JSON file refered to by URL with File.Load.

**TODOs:**

  _Priority 1_
*   Add functionality to read from a network URL with http or ftp
*   Add functionality to read from a string that was loaded or created by the calling program.
  
  _Priority 4_
*   Return 0 for success. Returns Error codes in the Future.

## parse
### Public Function parse(vBuffer As Variant, pParent As String, Optional pName As String) As Integer

#### Parameters

vBuffer -- JSON data. Generally the results of a call to JSON.decode but this function calls itself recursively. 

pParent -- The Key of the Array or Object that contains this chunk of JSON.

pName -- Optional. The Name of the Object or Array that contains this chunk of JSON.

#### Functionality

Populates the internal collection with data parsed from the passed in variant buffer. The passed in variant is not raw JSON but JSON that has been decoded by a call to JSON.decode. This function detects which of the JSON data types is contained by the passed in variant. If the buffer is an object or array it adds a token identifier to the collection and recursively calls itself. Once the data is parsed down to a value, the name and value pair are added to the collection. 

#### Return Values
Returns the JSType detected in the root of the current chunk.
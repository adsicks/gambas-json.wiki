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


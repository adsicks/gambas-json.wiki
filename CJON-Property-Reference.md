Please document all Properties and proposed properties for the CJSON class on this page.

# Read Only Properties

## Property Read NamedType As String 

Returns a string that describes the Type property. These are human readable strings that refer to the enumerated Type value. The valid values are:
* Boolean 
* Number
* String
* Array
* Object

## Property Read {Type} As Integer

Returns an Integer that represents an enum that describes the data type for the root of the document. The enumerated types correspond to the element values described in ECMA-404 and at [json.org](http://json.org). Can be used by the calling application to help with further processing. The valid return values are:

`{object} = &H05`
`{array} = &H04`
`{string} = &H03`
`{number} = &H02`
`{boolean} = &H01`
`{null} = &H00`


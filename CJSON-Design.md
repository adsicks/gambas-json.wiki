# File Level
# I/O Level
## String
## File System
## Net
### http
### ftp
# Nested Collection
# GUI
# Crud Methods
## CRUD Methods from the users to the View representation (TreeView).
### New

1. Clears the Viewing Area (TreeView)
2. Clears the Collection.
3. Sets title to 'untitled'

### Create
1. Gets context from the entity selected in the TreeView. Use $ for root as parent. Else use selected context as parent.
1. Makes the value entry visible.
1. Displays the parent at the top.
1. Value entry frame has a radio button for:
* Array
* Object
* Value

**Array** Array action is simply the Append method at the given entry point.

**Object** and **Value** If in an array an object or value can be inserted between other values in the list. If not in an array Append is the only method available.

#### Add
Add takes a name, a value, a parent, and optional before or after parameter. Before or after are taken from the TreeView context.

#### Insert
Insert takes a name, a value, a parent, and one of before element or after element. Takes before or after from the TreeView cursor context.

#### Append
Appends the entity to the end of the document.

CRUD Methods between the View representation and the Nested Collection representation.

CRUD Methods between the Nested Collection and the literal textual representation.

CRUD Methods between the literal textual representation and the source.

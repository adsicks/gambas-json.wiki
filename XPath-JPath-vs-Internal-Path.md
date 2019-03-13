|Element| XPath | JSONPath | ZPath |
|-------|-------|-------|----------|
| root  | /     |   $ | $ |
|current| . | @ | .|
|child | / | . or [] | / or /[] |
|parent| .. | n/a | .. |
|recursive descent | // | .. | $/* |
|subscript operator| [] | [] | [] |
| union operator | \| | [,] | &+ |
|array slice operator| n/a| [start\: end\: step] | [\<start\>-\<end\>]|
|script| [] | ?() | @\<cmd\> |


Returns a string, which is a substring of a string expression beginning at the start position (defaults to 1), in which a specified substring has been replaced with another substring a specified number of times.

## Syntax

**Replace**(_expression_, _find_, _replace_, [ _start_, [ _count_, [ _matchcase_ ]]])

The **Replace** function syntax has these named arguments:

|Part|Description|
|:-----|:-----|
|_expression_|Required. String expression containing substring to replace.|
|_find_|Required. Substring being searched for.|
|_replace_|Required. Replacement substring.|
|_start_|Optional. Start position for the substring of _expression_ to be searched and returned. If omitted, 1 is assumed.|
|_count_|Optional. Number of substring substitutions to perform. If omitted, the default value is -1, which means, make all possible substitutions.|
|_matchcase_|Optional. Boolean value indicating the kind of comparison to use when evaluating substrings.|

## Return values

**Replace** returns the following values:

|If|Replace returns|
|:-----|:-----|
|_expression_ is zero-length|Zero-length string ("")|
|_expression_ is **Null**|An error.|
|_find_ is zero-length|Copy of _expression_.|
|_replace_ is zero-length|Copy of _expression_ with all occurrences of _find_ removed.|
|_start_ > **Len**(_expression_)|Zero-length string. String replacement begins at the position indicated by _start_.|
|_count_ is 0|Copy of _expression_.|

## Remarks

The return value of the **Replace** function is a string, with substitutions made, that begins at the position specified by _start_ and concludes at the end of the _expression_ string. It's not a copy of the original string from start to finish.

## Example

```fb
#include "mff/UString.bi"

Dim strFull As String = "My name is Adam"

Print Replace(strFull, "Adam", "Victor")

Sleep
```

## See also

- [[Split method]]
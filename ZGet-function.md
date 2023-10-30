Dereferences a ZString pointer to <a href="https://www.freebasic.net/wiki/KeyPgString">String</a>.

## Syntax

Declare Function ***ZGet***(ByRef subject As ZString Ptr) As String

The **ZGet** function syntax has these named arguments:

|Part|Description|
|:-----|:-----|
|subject|Required. ZString Pointer to dereference. If the value is NULL, zero-length string ("") is returned.|

## Example

This example shows how to use the **ZGet** function.

```fb
#include "mff/UString.bi"

Dim p As ZString Ptr

Print ZGet(p)

p = Allocate(SizeOf(ZString) * 5)

*p = "Good"

Print ZGet(p)

Delete p

Sleep

```

## See also

- [[iGet function]]
- [[WGet function]]
Dereferences a WString pointer to <a href="https://www.freebasic.net/wiki/KeyPgWString">WString</a>.

## Syntax

Private Function ***WGet***(ByRef subject As WString Ptr) ByRef As WString

The **WGet** function syntax has these named arguments:

|Part|Description|
|:-----|:-----|
|subject|Required. WString Pointer to dereference. If the value is NULL, zero-length string ("") is returned.|

## Example

This example shows how to use the **WGet** function.

```fb
#include "mff/UString.bi"

Dim p As WString Ptr

Print WGet(p)

p = Allocate(SizeOf(WString) * 5)

*p = "Good"

Print WGet(p)

Delete p

Sleep

```

## See also

- [[iGet function|]]
- [[ZGet function]]
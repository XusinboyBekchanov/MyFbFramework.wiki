Returns a value of the Boolean type that is passed to it specifying the absolute value of a number.

## Syntax

Declare Function **_Abs**(Value As Boolean) As Integer
 
The required Value argument can be any valid numeric expression.

## Remarks

The absolute value of a value is its unsigned magnitude. For example, `_ABS(-1)` and `_ABS(1)` both return `1`.

## Example

This example uses the **_Abs** function to compute the absolute value of a boolean value.


```fb
#include once "Integer.bi"

Dim MyValue As Boolean = True
MyNumber = _Abs(MyValue)    ' Returns 1.
MyValue = False
MyNumber = _Abs(MyValue)    ' Returns 0.
```

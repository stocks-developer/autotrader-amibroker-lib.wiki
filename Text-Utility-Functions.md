Utility functions that work on text data. These functions are available in **text-util.afl**. To use these functions, add following line at the top of your afl:

```cpp
#include <text-util.afl>
```
# Functions

## **substring**
AmiBroker substring function. Returns a string that is a substring of the text. Implementation of Java substring function in AmiBroker. For more details see [javadoc](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html#substring-int-int-).
### Example
```cpp
result = substring("smiles", 1, 5);
// result will be "mile"
```
### Parameters
| Parameter | Type | Description |
| ------------- | ------------- | ------------- |
| text  | string | the text to operate on |
| beginIndex  | integer | the beginning index (inclusive), index of first character is zero |
| endIndex  | integer | the ending index (exclusive) |
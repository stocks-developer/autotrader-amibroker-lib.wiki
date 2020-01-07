Utility functions that work on text data. These functions are available in **text-util.afl**. To use these functions, add following line at the top of your afl:

```cpp
#include <text-util.afl>
```
# Functions

## **substring**

AmiBroker substring function. Returns a string that is a substring of the text. Implementation of Java substring function in AmiBroker.

| Parameter | Type | Description |
| ------------- | ------------- | ------------- |
| text  | string | the text to operate on |
| beginIndex  | integer | the beginning index (inclusive), index of first character is zero |
| endIndex  | integer | the ending index (exclusive) |
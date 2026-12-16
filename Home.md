Welcome to the amibroker-library wiki!

## Index
* Library
  * [Text Utilities](https://github.com/stocks-developer/autotrader-amibroker-lib/wiki/Text-Functions)
  * [File Utilities](https://github.com/stocks-developer/autotrader-amibroker-lib/wiki/File-Functions)
  * [Logging Utilites](https://github.com/stocks-developer/autotrader-amibroker-lib/wiki/Logging-Functions)
  * [Miscellaneous Utilites](https://github.com/stocks-developer/autotrader-amibroker-lib/wiki/Miscellaneous-Functions)
* [Coding Standards](https://github.com/stocks-developer/autotrader-amibroker-lib/wiki/Coding-Standards)

## Introduction
AmiBroker is a widely used tool by traders for doing analysis and writing trading strategies. However many users are new to programming and find it difficult initially to start coding. Also what we observed is that the built-in functions provided by AmiBroker are not sufficient in many cases. Hence there is a need to have a library which provides implementation of commonly used features.

We hope amibroker users find it helpful. This library is free for use & delivered under GNU General Public License.

AmiBroker libraries are available in AFL files, we will name each file as per following convention. **<pre>%category%-util.afl (Example: text-util.afl)</pre>**

**Usage**

1. Clone or [download](https://github.com/stocks-developer/autotrader-amibroker-lib/archive/refs/heads/master.zip) the repository & copy the AFL files into the **Formulas\Include** directory of your AmiBroker installation. (Example: C:\Program Files\AmiBroker\Formulas\Include)
2. Include these files at the top of your afl. 
```cpp
#include <text-util.afl>
```
3. Use the functions in your code.

**Help**

Any queries or change requests can be reported to <a href="mailto:help@stocksdeveloper.com">help@stocksdeveloper.in</a>
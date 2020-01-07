Welcome to the amibroker-library wiki!

AmiBroker is a widely used tool by traders for doing analysis and writing trading strategies. However many users are new to programming and find it difficult initially to start coding. Also what we observed is that the built-in functions provided by AmiBroker are not sufficient in many cases. Hence there is a need to have a library which provides implementation of commonly used features.

We hope amibroker users find it helpful. This library is free for use & delivered under GNU General Public License.

AmiBroker libraries are available in AFL files, we will name each file as per following convention. **<pre>%category%-util.afl (Example: text-util.afl)</pre>**

Following libaries are available:
<ul>
  <li><b>text-util.afl</b> - Provides various functions to operate on text data</li>
</ul>

**Usage**

1. Clone or download the repository & copy the AFL files into the **Formulas\Include** directory of your AmiBroker installation. (Example: C:\Program Files\AmiBroker\Formulas\Include)
2. Include these files at the top of your afl. **<pre>#include <text-util.afl></pre>**
3. Use the functions in your code.


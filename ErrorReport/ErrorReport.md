<h3>Description</h3>
Contains static variables and methods of the error reporting system.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center">Garbage Collection</div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>

<h3>Static Properties</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Default</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">reportFunction</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>}</code></div></td>
        <td><div align="center"><code><a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Debugging/show_debug_message.htm">show_debug_message</a></code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">errorData</div></td>
        <td><div align="center"><code>{<b>ErrorReport</b>.<a href="ErrorReport.ReportData">ReportData</a>[]}</code></div></td>
        <td><div align="center"><code>[]</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">reportFunctionLimit</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">errorDataLimit</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"><code>250</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">allowDuplicateReporting</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">ignoredErrorLocation</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>[]}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Arguments</b></div></td>
    </tr>
    <tr>
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>}</code></div></td>
    </tr>
</table>

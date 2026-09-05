<h3>Description</h3>
Constructs a Handler storing a reference to a function or an array of them and their arguments to execute them at later point. Single value specified as an argument will be provided to each execution. If multiple functions or methods are being executed, arguments specified in an array will be provided to calls at respective array positions as single argument, unless it is a nested array to provide every of its values as multiple arguments to a single call. Empty arrays provide zero arguments.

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

<h3>Properties</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Default</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">ID</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>|<a href="Overview#data-type-listing">function</a>[]}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">self.argument</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>|<a href="Overview#data-type-listing">any</a>[]|<a href="Overview#data-type-listing">any</a>[+]}</code></div></td>
        <td><div align="center"><code>[  ]</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">scope</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:instance|<a href="Overview#data-type-listing">struct</a>}</code></div></td>
        <td><div align="center"><code>other</code></div></td>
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
        <td><div align="center"><code>function {<a href="Overview#data-type-listing">function</a>|<a href="Overview#data-type-listing">function</a>[]}</code>
                                <br>
                                <code>argument? {<a href="Overview#data-type-listing">any</a>|<a href="Overview#data-type-listing">any</a>[]|<a href="Overview#data-type-listing">any</a>[+]}</code>
                                <br>
                                <code>scope? {<a href="Overview#data-type-listing">handle</a>:instance|<a href="Overview#data-type-listing">struct</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Callback</b>}</code></div></td>
    </tr>
</table>

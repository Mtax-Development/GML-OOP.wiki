<h3>Description</h3>
Constructs a Handler with properties of a single <b>Uniform</b> used to update values within its parent <a href="Shader">Shader</a>.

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
        <td><div align="center">parent</div></td>
        <td><div align="center"><code>{<a href="Shader">Shader</a>}</code></div></td>
        <td><div align="center"><code>other</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">name</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">handle</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">type</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">value</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>[]|<a href="Overview#data-type-listing">real</a>[]|<a href="Overview#data-type-listing">pointer</a>:texture[]}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">updateFunction</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>:shader_set_uniform_*_array|<a href="Overview#data-type-listing">function</a>:texture_set_stage}</code></div></td>
        <td><div align="center"><code>function() {}</code></div></td>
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
        <td><div align="center">New element</div></td>
        <td><div align="center"><code>name {<a href="Overview#data-type-listing">string</a>}</code>
                                <br>
                                <code>handle {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>type {<a href="Overview#data-type-listing">string</a>}</code>
                                <br>
                                <code>value {<a href="Overview#data-type-listing">int</a>[]|<a href="Overview#data-type-listing">real</a>[]|<a href="Overview#data-type-listing">pointer</a>:texture[]}</code>
                                <br>
                                <code>updateFunction? {<a href="Overview#data-type-listing">function</a>:shader_set_uniform_*_array|</code></div></td>
    </tr>
</table>

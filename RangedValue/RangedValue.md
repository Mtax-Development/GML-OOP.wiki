<h3>Description</h3>
Constructs a Container for a value enclosed in the specified <a href="Range">Range</a>.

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
        <td><div align="center">range</div></td>
        <td><div align="center"><code>{<a href="Range">Range</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">value</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>range.minimum</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">value_original</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>value</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Arguments</b></div></td>
        <td><div align="center"><b>Argument note</b></div></td>
    </tr>
    <tr>
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>range {<a href="Range">Range</a>}</code>
                                <br>
                                <code>value? {<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Unspecified value will be set to the minimum value of the <a href="Range">Range</a>.</div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<a href="Range">Range</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
</table>

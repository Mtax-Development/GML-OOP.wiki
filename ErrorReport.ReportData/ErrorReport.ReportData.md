<h3>Description</h3>
A Container constructor storing information about a reported error.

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
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">location</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:instance|<a href="Overview#data-type-listing">struct</a>|<a href="Overview#data-type-listing">string</a>|[]}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">detail</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">struct</a>:exception|<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">callstack</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>[]}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">time</div></td>
        <td><div align="center"><code>{<a href="DateTime">DateTime</a>|<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">No</div></td>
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
        <td><div align="center"><code>location {<a href="Overview#data-type-listing">handle</a>:instance|<a href="Overview#data-type-listing">string</a>|<a href="Overview#data-type-listing">struct</a>|[]}</code>
                                <br>
                                <code>detail {<a href="Overview#data-type-listing">string</a>|<a href="Overview#data-type-listing">struct</a>:exception}</code>
                                <br>
                                <code>callstack {<a href="Overview#data-type-listing">string</a>[]}</code>
                                <br>
                                <code>time? {<a href="DateTime">DateTime</a>|<a href="Overview#data-type-listing">string</a>}</code></div></td>
    </tr>
</table>

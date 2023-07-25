<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>key...</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>value...</code></div></td>
        <td><div align="center"><code>{<a href="List">List</a>|<a href="Overview#data-type-listing">int</a>:list}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Adds one or more key and value pairs to this <a href="Map">Map</a>, where the value is a <a href="List">List</a>. The added value will become bound to this <a href="Map">Map</a> and will be destroyed upon the destruction of this <a href="Map">Map</a>. While encoding this <a href="Map">Map</a> to JSON, binding Data Structures will allow their values be encoded as well, as opposed to just the reference <code><a href="Map#properties">ID</a></code>.

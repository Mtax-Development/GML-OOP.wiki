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
        <td><div align="center"><code>{<a href="Map">Map</a>|<a href="Overview#data-type-listing">handle</a>:map}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Adds one or more key and value pairs to this <code><a href="Map">Map</a></code>, where the value is other <code><a href="Map">Map</a></code>. The added value will become bound to this <code><a href="Map">Map</a></code> and will be destroyed upon the destruction of this <code><a href="Map">Map</a></code>. While encoding this <code><a href="Map">Map</a></code> to JSON, binding Data Structures will allow their values be encoded as well, as opposed to just the reference <code><a href="Map#properties">ID</a></code>.

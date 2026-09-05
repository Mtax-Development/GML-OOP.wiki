<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>flat?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">int</a>[+]}</code>

<h3>Description</h3>

Return an array containing nested arrays with multipliers for direction of offsets used in calculating position of each side of this <code><a href="Cube">Cube</a></code>. The returned array will either contain values for each vertex in a three-dimensional space, or if specified to be flat, values for each vertex in a two-dimensional space for use with a rotation matrix.

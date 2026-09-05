<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Vector3">Vector3</a>[]} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return normalized direction of each side of this Shape, based on the specified separate vertex location arrays, nested in arrays, which themselves are nested in an array for each side.

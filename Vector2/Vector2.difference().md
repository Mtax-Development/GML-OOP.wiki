<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>value</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Vector2">Vector2</a>|<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Vector2">Vector2</a>|<a href="Vector4">Vector4</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the result of substracting the specified value from the values of this <code><a href="Vector2">Vector2</a></code>. The result will be returned in a <code><a href="Vector2">Vector2</a></code>, unless the specified value was a <a href="Vector4">Vector4</a>, in which case it will be returned in a <a href="Vector4">Vector4</a>.

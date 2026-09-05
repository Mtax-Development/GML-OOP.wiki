<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>value?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Vector2">Vector2</a>|<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Vector2">Vector2</a>|<a href="Vector4">Vector4</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the difference using values of this <code><a href="Vector2">Vector2</a></code>. If a value was specified, a constructor with the differences between their respective values will be returned, either as a <a href="Vector4">Vector4</a> if specified as such or as a <code><a href="Vector2">Vector2</a></code> otherwise. If a value was not specified, a number representing the difference between values of this <code><a href="Vector2">Vector2</a></code> will be returned. This calculation ignores order of substraction, always returning a non-negative number.

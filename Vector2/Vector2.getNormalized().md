<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>magnitude?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Vector2">Vector2</a>}</code>

<h3>Description</h3>

Return the unit vector of this <code><a href="Vector2">Vector2</a></code>, which will have its values placed between -1 and 1, but with the same direction. These values are then multiplied by the specified magnitude. If this operation would be invalid, a directionless vector will be returned.

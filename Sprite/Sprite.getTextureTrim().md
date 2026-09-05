<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>frame?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>offsetFromCenterScale?</code></div></td>
        <td><div align="center"><code>{<a href="Scale">Scale</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Vector2">Vector2</a>|<a href="Vector4">Vector4</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the number of fully transparent pixels removed from each side of the specified frame during compilation, which occurs if this <code><a href="Sprite">Sprite</a></code> is in a texture group with automatic cropping enabled. The result will be returned in a <a href="Vector4">Vector4</a>, unless a <a href="Scale">Scale</a> was specified, in which case an offset from center of this <code><a href="Sprite">Sprite</a></code> will be returned in a <a href="Vector2">Vector2</a>, representing offset of pixels remaining after cropping, multiplied by that specified <a href="Scale">Scale</a>.

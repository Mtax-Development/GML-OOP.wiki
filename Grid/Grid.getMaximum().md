<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location?</code></div></td>
        <td><div align="center"><code>{<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">real</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the highest numerical value found in cells within the specified region of this <code><a href="Grid">Grid</a></code>. If the region contains values other than numerical, it might be found instead and will be returned as <code>{<a href="Overview#data-type-listing">undefined</a>}</code>.

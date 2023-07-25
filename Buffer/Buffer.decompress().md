<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>replace?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Buffer">Buffer</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Use the zlib compression to create a copy of this <a href="Buffer">Buffer</a> with entirety of its data decompressed. A decompressed <a href="Buffer">Buffer</a> will be returned. If this <a href="Buffer">Buffer</a> was replaced by it, self will be returned for this. Otherwise it will be a new, separate <a href="Buffer">Buffer</a>.

<h3>Arguments</h3>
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
    <tr>
        <td><div align="center"><code>size?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Buffer">Buffer</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Use the zlib compression to create a copy of this <code><a href="Buffer">Buffer</a></code> with entirety or part of its data compressed. A byte offset can be specified for where the operation will start and then continue until either the specified size in bytes was affected or the end of this <code><a href="Buffer">Buffer</a></code> is reached. A compressed <code><a href="Buffer">Buffer</a></code> will be returned. If this <code><a href="Buffer">Buffer</a></code> was replaced by it, self will be returned for this. Otherwise it will be a new, separate <code><a href="Buffer">Buffer</a></code>.

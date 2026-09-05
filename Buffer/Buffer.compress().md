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

Create a copy of this <code><a href="Buffer">Buffer</a></code> with either the entirety or a part of its data processed with zlib compression to reduce its size. A compressed <code><a href="Buffer">Buffer</a></code> will be returned, either as a separate copy or by replacing the reference of <code><a href="Buffer">Buffer</a></code>. A byte offset can be specified for where the operation will start and continue until either the specified amount of bytes was affected or the end of this <code><a href="Buffer">Buffer</a></code> was reached.

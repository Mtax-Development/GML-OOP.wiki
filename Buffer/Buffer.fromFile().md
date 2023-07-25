<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>path</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>:path}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>async_size?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">all</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Recreate a <a href="Buffer">Buffer</a> from the specified file containing a previously saved file and load it to this <a href="Buffer">Buffer</a>. A byte offset can be specified for where the operation will start. If no offset is specified, this <a href="Buffer">Buffer</a> will be replaced with a <a href="Buffer">Buffer</a> of Grow type and alignment of 1 byte. An async size can be specified, in which case this operation will be performed asynchronously and until the specified size in bytes loaded or the entire <a href="Buffer">Buffer</a> if the size was specified as <code>{<a href="Overview#data-type-listing">all</a>}</code>. If performed asynchronously, the file path will have "Default" added at the beginning of it automatically, also the <code><a href="Buffer#properties">ID</a></code> will be returned that will equal the value of the <code><a href="Buffer#properties">ID</a></code> key in SaveLoad asynchronous event. Otherwise <code>{<a href="Overview#data-type-listing">undefined</a>}</code> will be returned.

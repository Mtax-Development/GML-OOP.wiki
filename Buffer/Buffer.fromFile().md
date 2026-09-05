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

Recreate a <code><a href="Buffer">Buffer</a></code> from the specified file containing a previously saved file and load it to this <code><a href="Buffer">Buffer</a></code>. A byte offset can be specified for where the operation will start and continue until either the specified amount of bytes was affected or the end of this <code><a href="Buffer">Buffer</a></code> was reached. If no offset was specified, this <code><a href="Buffer">Buffer</a></code> will be replaced with a <code><a href="Buffer">Buffer</a></code> of Grow type and alignment of 1 byte. An amount of bytes can be specified to read asynchronously, in which case this operation will be performed asynchronously and until that amount was loaded or the entire <code><a href="Buffer">Buffer</a></code>, if the specified as <code>{<a href="Overview#data-type-listing">all</a>}</code>. If done so, the file path will have "Default" added at the beginning of it automatically, and an <code><a href="Buffer#properties">ID</a></code> will be returned for use in the SaveLoad asynchronous event. Otherwise, <code>{<a href="Overview#data-type-listing">undefined</a>}</code> will be returned.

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
        <td><div align="center"><code>size?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>async?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Save the data of this <code><a href="Buffer">Buffer</a></code> to the specified file. A byte offset can be specified for where the operation will start and continue until either the specified amount of bytes was affected or the end of this <code><a href="Buffer">Buffer</a></code> was reached. This operation can be performed asynchronously to prevent the application from stopping while it is in process. If done so, the file path will have "Default" added at the beginning of it and an <code><a href="Buffer#properties">ID</a></code> will be returned for use as the in SaveLoad asynchronous event. Otherwise, <code>{<a href="Overview#data-type-listing">undefined</a>}</code> will be returned.

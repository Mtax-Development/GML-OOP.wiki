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

Save the data of this <code><a href="Buffer">Buffer</a></code> to the specified file. A byte offset can be specified for where the operation will start and then continue until either the specified size in bytes was affected or the end of this <code><a href="Buffer">Buffer</a></code> is reached. This operation can be done asynchronously, which will prevent the game from stopping while in process. If performed asynchronously, the file path will have "Default" added at the beginning of it automatically, also the <code><a href="Buffer#properties">ID</a></code> will be returned that will equal the value of the <code><a href="Buffer#properties">ID</a></code> key in SaveLoad asynchronous event. Otherwise <code>{<a href="Overview#data-type-listing">undefined</a>}</code> will be returned.

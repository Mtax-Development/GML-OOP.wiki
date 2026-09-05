<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>type...</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_write.htm">buffer_[dataType]</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">real</a>|<a href="Overview#data-type-listing">string</a>|[]} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the data of the specified type from this <code><a href="Buffer">Buffer</a></code>, then advance its seek position by the number of bytes read. If multiple values are read, they will be returned in an array. All returned numbers are standardized as the <code>{<a href="Overview#data-type-listing">real</a>}</code> type, instead of returning data types unique to buffers.

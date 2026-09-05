<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>type</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_write.htm">buffer_[dataType]</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">bool</a>|<a href="Overview#data-type-listing">real</a>|<a href="Overview#data-type-listing">string</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>|<a href="Overview#data-type-listing">int</a>:0}</code>

<h3>Description</h3>

Return the value of the specified data type at the specified offset from the start of this <code><a href="Buffer">Buffer</a></code>, without interacting with the seek position.

<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>base</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_seek.htm">buffer_seek_*</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Set the seek position for this <code><a href="Buffer">Buffer</a></code>, which is the position at which simple read and write operations are performed, after which that position is then advanced by the number of bytes affected. To set that position, a base is used, which can be the start or end this <code><a href="Buffer">Buffer</a></code> or the position relative to the current one. In addition to the base, a byte offset can be specified, which can also be a negative number.

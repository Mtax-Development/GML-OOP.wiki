<h3>Description</h3>
Constructs a <b>Buffer</b>, which is a region of memory. Primarly used while moving data between places, such as through network or into files.
<br>
<br>
It contains data without consistent structure, where bytes of separate data pieces are lined up after another. To write or read them individually, the amount of bytes for each piece of data needs to be expressed by <code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_write.htm">buffer_[dataType]</a>}</code>. These constants can be known on the reading end or expected to be included inside the <b>Buffer</b> itself, to be read and then used to read data with that type.
<br>
<br>
The size of a data piece marks its end and the start usually does not need to be known, as each <b>Buffer</b> keeps track of its seek position when writing and reading data. That position is automatically advanced by the size of data that has been passed through, to be ready to work with the next piece of data. That position can be read and changed using respective methods, <a href="Buffer.getSeekPosition()">getSeekPosition()</a> and <a href="Buffer.setSeekPosition()">setSeekPosition()</a> methods, respectively. To set that position, <code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_seek.htm">buffer_seek_*</a>}</code> is used to set it either to the start of the data, the end or relative to current position. This position is set to start by default. If data was placed in the <b>Buffer</b> by means not requiring data types to be specified, that position will not be changed. Otherwise, writing data in such way will modify the seek position and it will need to be set before data when reading it.
<br>
<br>
Creating a <b>Buffer</b> is done by specifying <code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_get_type.htm">buffer_[bufferType]</a>}</code>, which can put a limit to its size in physical memory and how it can be used. Grow type is universal, as it does have a limit of size and data types. This information can be obtained using <a href="Buffer.getSize()">getSize()</a> and <a href="Buffer.getType()">getType()</a>.<br>Alignment of the data can also be declared upon creation, obtained with <a href="Buffer.getAlignment()">getAlignment()</a>. This is the amount of bytes the seek position travels through while writing and reading data, allowing space to be left in between of data pieces. This is generally not required within GameMaker Language itself and is used mostly while working with external systems. If not needed, it can remain at the default of 1.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><b>Buffer</b>.<a href="Buffer.destroy()">destroy()</a></code></div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>

<h3>Properties</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">ID</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:buffer}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Arguments</b></div></td>
    </tr>
    <tr>
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>size {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>type {<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_get_type.htm">buffer_[bufferType]</a>}</code>
                                <br>
                                <code>aligment? {<a href="Overview#data-type-listing">int</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">From VertexBuffer</div></td>
        <td><div align="center"><code>vertex<b>Buffer</b> {<a href="VertexBuffer">VertexBuffer</a>}</code>
                                <br>
                                <code>type {<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_get_type.htm">buffer_[bufferType]</a>}</code>
                                <br>
                                <code>alignment? {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>vertex_first? {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>vertex_count? {<a href="Overview#data-type-listing">int</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Wrapper</div></td>
        <td><div align="center"><code>other {<a href="Overview#data-type-listing">handle</a>:buffer}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Buffer</b>}</code></div></td>
    </tr>
</table>

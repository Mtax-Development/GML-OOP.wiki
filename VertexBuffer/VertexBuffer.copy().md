<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>other</code></div></td>
        <td><div align="center"><code>{<a href="Buffer">Buffer</a>|<a href="VertexBuffer">VertexBuffer</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>size?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">all</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>other_offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Copy all data or its segment from other <a href="VertexBuffer">Vertex Buffer</a> or <a href="Buffer">Buffer</a> to this one. For both, an offset can be specified for where the operation will start and then continue until the end of either the specified segment or <a href="Buffer">Buffer</a> was reached. This operation is performed differently depending on specified source: 
<br>
&emsp; • <a href="VertexBuffer">Vertex Buffer</a>: Size and offsets are measured in number of vertices affected. 
<br>
&emsp; • <a href="Buffer">Buffer</a>: Size and offsets are measured with number of bytes affected. This <a href="VertexBuffer">Vertex Buffer</a> must already be formatted with a <a href="VertexFormat">Vertex Format</a>, meaning it was activated and then deactivated, even if no vertices were added to it.

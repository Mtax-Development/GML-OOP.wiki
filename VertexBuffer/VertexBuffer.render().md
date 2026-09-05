<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>primitive_type</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:pr_*}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>texture?</code></div></td>
        <td><div align="center"><code>{po<a href="Overview#data-type-listing">int</a>er|<a href="Overview#data-type-listing">int</a>:-1}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Draw vertices contained in this <a href="VertexBuffer">Vertex Buffer</a> to the currently <code><a href="VertexBuffer#properties">active</a></code> <a href="Surface">Surface</a>, using the specified primitive type and either the specified or no texture, provided following requirements are met: 
<br>
&emsp; • A number of vertices appropriate for the specified primitive type is contained in this <a href="VertexBuffer">Vertex Buffer</a>. 
<br>
&emsp; • Vertices were added to this <a href="VertexBuffer">Vertex Buffer</a> with the same number and order of types of primitive data as in used <a href="VertexFormat">Vertex Format</a>. 
<br>
&emsp; • A <a href="Shader">Shader</a> is currently <code><a href="VertexBuffer#properties">active</a></code> to operate exact the number and types of primitive data used in <a href="VertexFormat">Vertex Format</a>.

<h3>Description</h3>
Constructs an element storing <a href="VertexBuffer">Vertex Buffer</a> rendering information.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><a href="VertexBuffer">VertexBuffer</a>.<b>PrimitiveRenderData</b>.<a href="VertexBuffer.PrimitiveRenderData.destroy()">destroy()</a></code></div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>

<h3>Properties</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Default</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">vertexBuffer</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:pr_*}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">primitiveType</div></td>
        <td><div align="center"><code>{<a href="VertexFormat">VertexFormat</a>|<a href="Overview#data-type-listing">function</a>:vertex_position_3d}</code></div></td>
        <td><div align="center"><code>VertexFormat.passthrough</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">vertexFormat</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">pointer</a>|<a href="Overview#data-type-listing">int</a>:-1}</code></div></td>
        <td><div align="center"><code>-1</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Arguments</b></div></td>
    </tr>
    <tr>
        <td><div align="center">New element</div></td>
        <td><div align="center"><code>primitiveType {<a href="Overview#data-type-listing">constant</a>:pr_*}</code>
                                <br>
                                <code>vertexFormat? {<a href="VertexFormat">VertexFormat</a>|<a href="Overview#data-type-listing">function</a>:vertex_position_3d}</code>
                                <br>
                                <code>texture? {<a href="Overview#data-type-listing">pointer</a>|<a href="Overview#data-type-listing">int</a>:-1}</code></div></td>
    </tr>
</table>

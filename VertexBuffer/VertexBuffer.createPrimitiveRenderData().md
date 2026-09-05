<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>primitiveType</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:pr_*}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>vertexFormat?</code></div></td>
        <td><div align="center"><code>{<a href="VertexFormat">VertexFormat</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>texture?</code></div></td>
        <td><div align="center"><code>{po<a href="Overview#data-type-listing">int</a>er|<a href="Overview#data-type-listing">int</a>:-1}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="VertexBuffer">VertexBuffer</a>.<a href="VertexBuffer.PrimitiveRenderData">PrimitiveRenderData</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return a constructor containing the specified rendering information of this <a href="VertexBuffer">Vertex Buffer</a>.

<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>string?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>:<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>font?</code></div></td>
        <td><div align="center"><code>{<a href="Font">Font</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location?</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>align?</code></div></td>
        <td><div align="center"><code>{<a href="TextAlign">TextAlign</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>scale?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Scale">Scale</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>angle?</code></div></td>
        <td><div align="center"><code>{<a href="Angle">Angle</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>color?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>alpha?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>vertexBuffer?</code></div></td>
        <td><div align="center"><code>{<a href="VertexBuffer">VertexBuffer</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="VertexBuffer">VertexBuffer</a>.<a href="VertexBuffer.PrimitiveRenderData">PrimitiveRenderData</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return rendering data of this constructor in a <a href="VertexBuffer">Vertex Buffer</a>, using its current data or specified temporarily replaced parts. If specifying an already activated <a href="VertexBuffer">Vertex Buffer</a>, it have been activated using a texture pointer of the exact same <a href="Font">Font</a>. If a <a href="Font">Font</a> stored in a Signed Distance Field is used, rendering data will be returned with event setup to resolve Signed Distance Field rendering through a built-in <a href="Shader">Shader</a>.

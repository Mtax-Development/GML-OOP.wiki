<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location?</code></div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>scale?</code></div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>angle?</code></div></td>
        <td><div align="center"><code>{<a href="EulerAngle">EulerAngle</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>sprite?</code></div></td>
        <td><div align="center"><code>{<a href="Sprite">Sprite</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>color?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Overview#data-type-listing">int</a>:color[]}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>alpha?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>excludedSide?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">int</a>[]}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>vertexBuffer?</code></div></td>
        <td><div align="center"><code>{<a href="VertexBuffer">VertexBuffer</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="VertexBuffer">VertexBuffer</a>.<a href="VertexBuffer.PrimitiveRenderData">PrimitiveRenderData</a>[]}</code>

<h3>Description</h3>

Return rendering data of this constructor in <a href="VertexBuffer">Vertex Buffer</a>s, using its current data or specified temporarily replaced parts. A single <a href="VertexBuffer">Vertex Buffer</a> can be specified instead to place rendering data in it, instead of creating several new ones, affecting rendered transparency. If specified while being currently active, it will not be deactivated after this operation. Rendering data for six sides will be returned in an array, except for sides that were excluded by specifying their numbers, starting from 1 in following order: Top, Bottom, Left, Front, Right, Back.

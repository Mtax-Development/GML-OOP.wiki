<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location1?</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location2?</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location3?</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>fill_color?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color3">Color3</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>fill_alpha?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>outline_scale?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>outline_color?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color2">Color2</a>|<a href="Color3">Color3</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>outline_alpha?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>outline?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>|<a href="Overview#data-type-listing">all</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>vertexBuffer?</code></div></td>
        <td><div align="center"><code>{<a href="VertexBuffer">VertexBuffer</a>|<a href="VertexBuffer">VertexBuffer</a>[]}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="VertexBuffer">VertexBuffer</a>.<a href="VertexBuffer.PrimitiveRenderData">PrimitiveRenderData</a>|</code>

<h3>Description</h3>

Return rendering data of this constructor in a <a href="VertexBuffer">Vertex Buffer</a>, using its current data or specified temporarily replaced parts. Multiple values can be returned in an array if separate <a href="VertexBuffer">Vertex Buffer</a>s were specified for fill and outline. Data for invisible or invalid render will be excluded.

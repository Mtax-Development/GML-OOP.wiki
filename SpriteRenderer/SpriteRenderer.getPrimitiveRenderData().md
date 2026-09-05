<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>sprite?</code></div></td>
        <td><div align="center"><code>{<a href="Sprite">Sprite</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location?</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>|<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>frame?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>scale?</code></div></td>
        <td><div align="center"><code>{<a href="Scale">Scale</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>angle?</code></div></td>
        <td><div align="center"><code>{<a href="Angle">Angle</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>color?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color4">Color4</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>part?</code></div></td>
        <td><div align="center"><code>{<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>origin?</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">any</a>[+]}</code>

<h3>Description</h3>

Return an array containg rendering data for each vertex rendered by this constructor, consisting of its primitive type, location, color and <code><a href="SpriteRenderer#properties">alpha</a></code> value, based on the data of this constructor or its specified replaced parts.

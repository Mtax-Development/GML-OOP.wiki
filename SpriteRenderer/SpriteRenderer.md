<h3>Description</h3>
Constructs a handler storing information for <a href="Sprite">Sprite</a> rendering.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center">Garbage Collection</div></td>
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
        <td><div align="center">sprite</div></td>
        <td><div align="center"><code>{<a href="Sprite">Sprite</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">location</div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>|<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">frame</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">scale</div></td>
        <td><div align="center"><code>{<a href="Scale">Scale</a>}</code></div></td>
        <td><div align="center"><code>Scale(1, 1)</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">angle</div></td>
        <td><div align="center"><code>{<a href="Angle">Angle</a>}</code></div></td>
        <td><div align="center"><code>Angle(0)</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">color</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color4">Color4</a>}</code></div></td>
        <td><div align="center"><code>c_white</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">alpha</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>1</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">part</div></td>
        <td><div align="center"><code>{<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">origin</div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">target</div></td>
        <td><div align="center"><code>{<a href="Surface">Surface</a>|<a href="Overview#data-type-listing">int</a>:surface}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Events</h3>
<table>
    <tr>
        <td><div align="center"><b>Pre-execution</b></div></td>
        <td><div align="center"><b>Post-execution</b></div></td>
    </tr>
    <tr>
        <td><div align="center">beforeRender</div></td>
        <td><div align="center">afterRender</div></td>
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
        <td><div align="center"><code>sprite? {<a href="Sprite">Sprite</a>}</code>
                                <br>
                                <code>location? {<a href="Vector2">Vector2</a>|<a href="Vector4">Vector4</a>}</code>
                                <br>
                                <code>frame? {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>scale? {<a href="Scale">Scale</a>}</code>
                                <br>
                                <code>angle? {<a href="Angle">Angle</a>}</code>
                                <br>
                                <code>color? {<a href="Overview#data-type-listing">int</a>:color|<a href="Color4">Color4</a>}</code>
                                <br>
                                <code>alpha? {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>part? {<a href="Vector4">Vector4</a>}</code>
                                <br>
                                <code>origin? {<a href="Vector2">Vector2</a>}</code>
                                <br>
                                <code>target? {<a href="Surface">Surface</a>|<a href="Overview#data-type-listing">int</a>:surface}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>SpriteRenderer</b>}</code></div></td>
    </tr>
</table>

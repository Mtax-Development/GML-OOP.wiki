<h3>Description</h3>
Constructs a three-dimensional <b>Cube</b> Shape, made of six rectangular sides. The specified location is its center, from where it is then scaled.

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
        <td><div align="center">location</div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">scale</div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">angle</div></td>
        <td><div align="center"><code>{<a href="EulerAngle">EulerAngle</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">sprite</div></td>
        <td><div align="center"><code>{<a href="Sprite">Sprite</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">color</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Overview#data-type-listing">int</a>:color[]}</code></div></td>
        <td><div align="center"><code>c_white</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">alpha</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
        <td><div align="center"><code>1</code></div></td>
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
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>location {<a href="Vector3">Vector3</a>}</code>
                                <br>
                                <code>scale {<a href="Vector3">Vector3</a>}</code>
                                <br>
                                <code>angle? {<a href="EulerAngle">EulerAngle</a>}</code>
                                <br>
                                <code>sprite? {<a href="Sprite">Sprite</a>}</code>
                                <br>
                                <code>color? {<a href="Overview#data-type-listing">int</a>:color|<a href="Overview#data-type-listing">int</a>:color[]}</code>
                                <br>
                                <code>alpha? {<a href="Overview#data-type-listing">real</a>|<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Cube</b>}</code></div></td>
    </tr>
</table>

<h3>Description</h3>
Constructs a Container for three-dimensional coordinates: x, y and z.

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
        <td><div align="center">x</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">y</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">z</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Arguments</b></div></td>
        <td><div align="center"><b>Argument note</b></div></td>
    </tr>
    <tr>
        <td><div align="center">Three numbers</div></td>
        <td><div align="center"><code>x {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>y {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>z {<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">One number for all values</div></td>
        <td><div align="center"><code>value {<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">From array</div></td>
        <td><div align="center"><code>array {<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
        <td><div align="center">Array positions will be applied depending on its size:
                                <br>
                                1: <code>array[0]</code> will be set to x, y and z.
                                <br>
                                3+: <code>array[0]</code> will be set to x, <code>array[1]</code> will be set to y, <code>array[2]</code> will be set to z.</div></td>
    </tr>
    <tr>
        <td><div align="center">Vector2 + value</div></td>
        <td><div align="center"><code>vector {<a href="Vector2">Vector2</a>}</code>
                                <br>
                                <code>value {<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Vector3</b>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
</table>

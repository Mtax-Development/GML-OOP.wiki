<h3>Description</h3>
Constructs a <b>Scale</b> container that can be used for drawing or manipulated in other ways.
<br>
<br>
It is a universal constructor containing two values that can be expressed on a two-dimensional plane, horizontal as x and vertical as y. The value of 1 represents the default scale of the axis. Any other value is a multiplication of that scale. Negative values represent a mirroring on that axis.
<br>
<br>
<a href="Vector2">Vector2</a> is a similar constructor with the same properties, but for a universal purpose.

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
        <td><div align="center"><code>1</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">y</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>1</code></div></td>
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
        <td><div align="center">Two values</div></td>
        <td><div align="center"><code>x {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>y {<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">One number for all values</div></td>
        <td><div align="center"><code>value {<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Default for all values</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">From array</div></td>
        <td><div align="center"><code>array {<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
        <td><div align="center">Array positions will be applied depending on its size: <code><code>1</code>: <code>array[0]</code> will be set to x and y. 2+: <code>array[0]</code> will be set to x</code>, array[<code>1</code>] will be set to y.</div></td>
    </tr>
    <tr>
        <td><div align="center">From Vector2</div></td>
        <td><div align="center"><code>other {<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Scale</b>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
</table>

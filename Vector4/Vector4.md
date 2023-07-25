<h3>Description</h3>
Constructs a Vector container for two x and y coordinate pairs.
<br>
<br>
It is a universal constructor containing two sets of values expressing two points on a two-dimensional plane, horizontal as x and vertical as y. This is the minimum information request to construct a rectangular shape in such space, which is the usual use of this constructor.
<br>
<br>
<a href="Vector2">Vector2</a> is a similar constructor with only one set of such values.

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
        <td><div align="center">x1</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">y1</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">x2</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">y2</div></td>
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
        <td><div align="center">Four numbers</div></td>
        <td><div align="center"><code>x1 {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>y1 {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>x2 {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>y2 {<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">One number for all values</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>} value</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Number pair</div></td>
        <td><div align="center"><code>first {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>second {<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">First number will be set to x1 and y1.Second number will be set to x2 and y2.</div></td>
    </tr>
    <tr>
        <td><div align="center">From array</div></td>
        <td><div align="center"><code>array {<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
        <td><div align="center">Array positions will be applied depending on its size: <code><code>1</code>: <code>array[0]</code> will be set to all values. 2: <code>array[0]</code> will be set to x<code>1</code> and y<code>1</code></code>, array[<code>1</code>] will be set to
                                <br>
                                x2 and y2. 4+: <code>array[0]</code> will be set to x<code>1</code>, array[<code>1</code>] will be set to y<code>1</code>, <code>array[2]</code> will be set to x2, <code>array[3]</code> will be set to y2.</div></td>
    </tr>
    <tr>
        <td><div align="center">From Scale or Vector2</div></td>
        <td><div align="center"><code>other {<a href="Scale">Scale</a>|<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Vector2 pair</div></td>
        <td><div align="center"><code>first {<a href="Vector2">Vector2</a>}</code>
                                <br>
                                <code>second {<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Vector4</b>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
</table>

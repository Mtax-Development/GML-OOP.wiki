<h3>Description</h3>
Constructs a container for four colors. For rectangular shapes, these colors are organized by the following coordinates: 
<br>
&emsp; • color1: X1 Y1 
<br>
&emsp; • color2: X2 Y1 
<br>
&emsp; • color3: X2 Y2 
<br>
&emsp; • color4: X1 Y2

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
        <td><div align="center">color1</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center"><code>c_white</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">color2</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center"><code>c_white</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">color3</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center"><code>c_white</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">color4</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center"><code>c_white</code></div></td>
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
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>color1? {<a href="Overview#data-type-listing">int</a>:color}</code>
                                <br>
                                <code>color2? {<a href="Overview#data-type-listing">int</a>:color}</code>
                                <br>
                                <code>color3? {<a href="Overview#data-type-listing">int</a>:color}</code>
                                <br>
                                <code>color4? {<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Default for all values</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center">The color values will be set to white.</div></td>
    </tr>
    <tr>
        <td><div align="center">One color for all values</div></td>
        <td><div align="center"><code>color {<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Color2 + color + color</div></td>
        <td><div align="center"><code>other {<a href="Color2">Color2</a>}</code>
                                <br>
                                <code>color {<a href="Overview#data-type-listing">int</a>:color}</code>
                                <br>
                                <code>color {<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center">In any order, it will be reflected in the values of this constructor.</div></td>
    </tr>
    <tr>
        <td><div align="center">Color2 pair</div></td>
        <td><div align="center"><code>first {<a href="Color2">Color2</a>}</code>
                                <br>
                                <code>second {<a href="Color2">Color2</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Color3 + color</div></td>
        <td><div align="center"><code>other {<a href="Color3">Color3</a>}</code>
                                <br>
                                <code>color {<a href="Overview#data-type-listing">int</a>:color}</code></div></td>
        <td><div align="center">In any order, it will be reflected in the values of this constructor.</div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Color4</b>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
</table>

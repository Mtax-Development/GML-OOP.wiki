<h3>Description</h3>
Constructs a <b>Circle</b> Shape, which is a region within radius from specified center. When rendered, it is a series of triangles placed circularly from center, the amount of which equals the specified precision.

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
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">radius</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">fill_color</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color2">Color2</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">fill_alpha</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>1</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">outline_size</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">outline_color</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color2">Color2</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">outline_alpha</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>1</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">precision</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:divisibleBy4}</code></div></td>
        <td><div align="center"><code>24</code></div></td>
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
        <td><div align="center"><code>location {<a href="Vector2">Vector2</a>}</code>
                                <br>
                                <code>radius? {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>fill_color? {<a href="Overview#data-type-listing">int</a>:color|<a href="Color2">Color2</a>}</code>
                                <br>
                                <code>fill_alpha? {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>outline_size? {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>outline_color? {<a href="Overview#data-type-listing">int</a>:color|<a href="Color2">Color2</a>}</code>
                                <br>
                                <code>outline_alpha? {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>precision? {<a href="Overview#data-type-listing">int</a>:divisibleBy4}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Circle</b>}</code></div></td>
    </tr>
</table>

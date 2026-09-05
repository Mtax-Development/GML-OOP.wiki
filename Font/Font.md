<h3>Description</h3>
Constructs a <b>Font</b> Resource defining glyphs used in text rendering.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><b>Font</b>.<a href="Font.destroy()">destroy()</a></code></div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>

<h3>Properties</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">ID</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:font}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">type</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">assetName</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">fontName</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">sprite</div></td>
        <td><div align="center"><code>{<a href="Sprite">Sprite</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">size</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">bold</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">italic</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">first</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">glyphs</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">antialiasing</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">proportional</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">separation</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">signedDistanceField</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">signedDistanceFieldSpread</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Arguments</b></div></td>
    </tr>
    <tr>
        <td><div align="center">Wrapper</div></td>
        <td><div align="center"><code>font {<a href="Overview#data-type-listing">handle</a>:font}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">From file</div></td>
        <td><div align="center"><code>path {<a href="Overview#data-type-listing">string</a>:path}</code>
                                <br>
                                <code>size {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>bold {<a href="Overview#data-type-listing">bool</a>}</code>
                                <br>
                                <code>italic {<a href="Overview#data-type-listing">bool</a>}</code>
                                <br>
                                <code>glyphs {<a href="Range">Range</a>}</code>
                                <br>
                                <code>antialiasing? {<a href="Overview#data-type-listing">bool</a>}</code>
                                <br>
                                <code>signedDistanceFieldSpread? {<a href="Overview#data-type-listing">int</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Sprite (UTF-8)</div></td>
        <td><div align="center"><code>sprite {<a href="Sprite">Sprite</a>}</code>
                                <br>
                                <code>first {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>proportional {<a href="Overview#data-type-listing">bool</a>}</code>
                                <br>
                                <code>separation {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>antialiasing? {<a href="Overview#data-type-listing">bool</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Sprite (glyph map)</div></td>
        <td><div align="center"><code>sprite {<a href="Sprite">Sprite</a>}</code>
                                <br>
                                <code>glyphs {<a href="Overview#data-type-listing">string</a>}</code>
                                <br>
                                <code>proportional {<a href="Overview#data-type-listing">bool</a>}separation{<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>antialiasing? {<a href="Overview#data-type-listing">bool</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Font</b>}</code></div></td>
    </tr>
</table>

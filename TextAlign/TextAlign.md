<h3>Description</h3>
Constructs a container for two text alignment constants, used in text rendering.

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
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Text/draw_set_halign.htm">fa_[halign]</a>}</code></div></td>
        <td><div align="center"><code>fa_left</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">y</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Text/draw_set_valign.htm">fa_[valign]</a>}</code></div></td>
        <td><div align="center"><code>fa_top</code></div></td>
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
        <td><div align="center"><code>x? {<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Text/draw_set_halign.htm">fa_[halign]</a>}</code>
                                <br>
                                <code>y? {<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Text/draw_set_valign.htm">fa_[valign]</a>}</code></div></td>
        <td><div align="center">Unspecified values will be set to the following:
                                <br>
                                x: <a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Text/draw_set_halign.htm">fa_left</a>
                                <br>
                                y: <a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Text/draw_set_valign.htm">fa_top</a></div></td>
    </tr>
    <tr>
        <td><div align="center">From array</div></td>
        <td><div align="center"><code>array {<a href="Overview#data-type-listing">constant</a>:textalign[]}</code></div></td>
        <td><div align="center">The first array position will be set to the x property and the second array position will be set to y property.</div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>TextAlign</b>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
</table>

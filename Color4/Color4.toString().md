<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>multiline?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>colorHSV?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">string</a>}</code>

<h3>Description</h3>

Create a string representing this constructor. Overrides the <a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/string.htm">string()</a> conversion. Content will be represented as color names for built-in constants or values of RGB components, unless specified to use HSV components instead. 
<br>
<br>
<b>NOTE:</b> The constant value for Silver is the same as for Light Gray. It cannot be differentiated and will not be represented.

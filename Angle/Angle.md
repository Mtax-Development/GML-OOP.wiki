<h3>Description</h3>
Constructs a container for a 360-degree <b>Angle</b>, wrapped from 0 to 359.
<br>
<br>
Values related to angles are automatically treated as wrapped into the 360° range when used by built-in functions, but the actual number provided to them is able to remain outside of that range. This constructor manages that value through its <a href="Angle.set()">set()</a> and <a href="Angle.modify()">modify()</a> methods. With them, the value is set to its equivalent in the 360° range, where 0 and 360 are treated as the same number, with 0 being prioritized. This improves the readability of the value, as it otherwise can be hard to recognize when the value operates on high numbers, especially if it was continously modified.
<br>
<br>
2D images will become tilted if rendered at value other than 0. Generally, adding to the value will tilt the image left and substracting from it will tilt the image right.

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
        <td><div align="center">value</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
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
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>value? {<a href="Overview#data-type-listing">real</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Default value</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Angle</b>}</code></div></td>
    </tr>
</table>

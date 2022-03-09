<h3>Description</h3>
A container for a mathematical 360-degree angle expressing the direction or a visual representation of a concept in a two-dimensional space. Its value should be modified through the methods of the constructor, which will always wrap the value into a 0 to 359 range.
<br>
<br>
In GameMaker Studio 2, the angle equaling <code>0</code> generally refers to a concept of moving or facing right. Substracting a number from that value will cause a clockwise rotation and adding a number from that value will cause anti-clockwise rotation by that number of degrees. Numbers exceeding the angle range will be wrapped internally when used.

<h4>Specification</h4>
<table style="text-align:center;">
    <tr>
        <td><b><div align="center">Destruction</div></b></td>
        <td><b><div align="center">Elements</div></b></td>
    </tr>
    <tr>
        <td><div align="center">Garbage Collection</div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>

<h4>Properties</h4>
<table>
    <tr>
        <td><b><div align="center">Name</td>
        <td><b><div align="center">Type</div></b></td>
        <td><b><div align="center">Default</div></b></td>
        <td><b><div align="center">Modifiable</div></b></td>
    </tr>
    <tr>
        <td><div align="center">value</div></td>
        <td><div align="center"><code>{real}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h4>Construction types</h4>
<table>
    <tr>
        <td><b><div align="center">Name</td>
        <td><b><div align="center">Arguments</div></b></td>
        <td><b><div align="center">Description</div></b></td>
    </tr>
    <tr>
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>{real} value</code></div></td>
        <td>Assigns the specified number to the <code>value</code> property of the constructor after wrapping it to a 0 to 359 range.</td>
    </tr>
    <tr>
        <td><div align="center">Default value</div></td>
        <td><div align="center"><code>{void}</code></div></td>
        <td>Assigns <code>0</code> to the <code>value</code> property of the constructor.</td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{undefined}</code></div></td>
        <td>Non-functional construction that assigns <code>{undefined}</code> to the <code>value</code> property of the constructor.</td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>{Angle} other</code></div></td>
        <td>Assigns the value of the <code>value</code> property from specified constructor to the <code>value</code> property of this constructor after wrapping it to a 0 to 359 range.</td>
    </tr>
</table>

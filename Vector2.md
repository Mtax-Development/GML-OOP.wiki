<h3>Description</h3>
A universal container for two numbers representing <code>x</code> (horizontal) and <code>y</code> (vertical) parameters of a point in two-dimensional space.
<br>
<br>
<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector4">Vector4</a> is a similar container constructor for two pairs of <code>x</code> and <code>y</code> values.
<br>
<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Scale">Scale</a> is a similar container constructor for <code>x</code> and <code>y</code> values intended to represent scaling of two-dimensional graphics.

<h3>Specification</h3>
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

<h3>Properties</h3>
<table>
    <tr>
        <td><b><div align="center">Name</td>
        <td><b><div align="center">Type</div></b></td>
        <td><b><div align="center">Default</div></b></td>
        <td><b><div align="center">Modifiable</div></b></td>
    </tr>
    <tr>
        <td><div align="center">x</div></td>
        <td><div align="center"><code>{real}</code></div></td>
        <td><div align="center"><code>{undefined}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">y</div></td>
        <td><div align="center"><code>{real}</code></div></td>
        <td><div align="center"><code>{undefined}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><b><div align="center">Name</td>
        <td><b><div align="center">Arguments</div></b></td>
        <td><b><div align="center">Description</div></b></td>
    </tr>
    <tr>
        <td><div align="center">Two numbers</div></td>
        <td><div align="center"><code>{real} x</code>
                                <br>
                                <code>{real} y</code></div></td>
        <td>Assigns the specified values to the <code>x</code> and <code>y</code> properties respectively.</td>
    </tr>
    <tr>
        <td><div align="center">One number for all values</div></td>
        <td><div align="center"><code>{real} value</code></div></td>
        <td>Assigns the specified value to both <code>x</code> and <code>y</code> properties.</td>
    </tr>
    <tr>
        <td><div align="center">From array</div></td>
        <td><div align="center"><code>{real[]} array</code></div></td>
        <td>Assigns the <code>x</code> and <code>y</code> properties depending on the size of the array:</div>
        <br>
        - Exactly 1: The value in the first position of the array is assigned to both <code>x</code> and <code>y</code> properties.
        <br>
        - 2 or more: The value in the first position of the array is assigned to <code>x</code> property and value in the second position of the array is assigned to <code>y</code> property.</td>
    </tr>
    <tr>
        <td><div align="center">From Scale</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Scale">Scale</a>} other</code></div></td>
        <td>Assigns the <code>x</code> and <code>y</code> properties of the specified <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Scale">Scale</a></code> constructor to the properties of this constructor.</td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{void|undefined}</code></div></td>
        <td>Non-functional construction which assigns <code>{undefined}</code> to the <code>x</code> and <code>y</code> properties.</td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>{<b>Vector2</b>} other</code></div></td>
        <td>Assigns the <code>x</code> and <code>y</code> properties of the specified <code><b>Vector2</b></code> constructor to the properties of this constructor.</td>
    </tr>
</table>
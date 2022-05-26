<h3>Description</h3>
A universal container for two pairs of numbers representing <code>x1</code> and <code>x2</code> (horizontal), as well as and <code>y1</code> and <code>y2</code> (vertical) parameters of a two points in two-dimensional space. This is also the minimum amount of information necessary to form an unrotated <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Rectangle">Rectangle</a>.
<br>
<br>
<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a> is a similar container constructor for one pair of <code>x</code> and <code>y</code> values.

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
        <td><div align="center">x1</div></td>
        <td><div align="center"><code>{real}</code></div></td>
        <td><div align="center"><code>{undefined}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">y1</div></td>
        <td><div align="center"><code>{real}</code></div></td>
        <td><div align="center"><code>{undefined}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">x2</div></td>
        <td><div align="center"><code>{real}</code></div></td>
        <td><div align="center"><code>{undefined}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">y2</div></td>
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
        <td><div align="center">Four numbers</div></td>
        <td><div align="center"><code>{real} x1</code>
                                <br>
                                <code>{real} y1</code>
                                <br>
                                <code>{real} x2</code>
                                <br>
                                <code>{real} y2</code></div></td>
        <td>Assigns the specified values to the <code>x1</code>, <code>y1</code>, <code>x2</code> and <code>y2</code> properties respectively.</td>
    </tr>
    <tr>
        <td><div align="center">One number for all values</div></td>
        <td><div align="center"><code>{real} value</code></div></td>
        <td>Assigns the specified value to all of <code>x1</code>, <code>y1</code>, <code>x2</code> and <code>y2</code> properties.</td>
    </tr>
    <tr>
        <td><div align="center">Number pair</div></td>
        <td><div align="center"><code>{real} first</code>
                                <br>
                                <code>{real} second</code></code></div></td>
        <td>Assigns the first specified value to both <code>x1</code> and <code>y1</code> properties and the second specified value to both <code>x2</code> and <code>y2</code> properties.</td>
    </tr>
    <tr>
        <td><div align="center">From array</div></td>
        <td><div align="center"><code>{real[]} array</code></div></td>
        <td>Assigns the <code>x1</code>, <code>y1</code>, <code>x2</code> and <code>y2</code> properties depending on the size of the array:</div>
        <br>
        - Exactly 1: The value in the first position of the array is assigned to all of <code>x1</code>, <code>y1</code>, <code>x2</code> and <code>y2</code> properties.
        <br>
        - Exactly 2: The value in the first position of the array is assigned to <code>x1</code> and <code>y1</code> properties and value in the second position of the array is assigned to <code>x2</code> and <code>y2</code> properties.
        <br>
        - 4 or more: The first four positions of the array are assigned to the <code>x1</code>, <code>y1</code>, <code>x2</code> and <code>y2</code> properties respectively.</td>
    </tr>
    <tr>
        <td><div align="center">From Scale or Vector2</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Scale">Scale</a>|<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a>} other</code></div></td>
        <td>Assigns the <code>x</code> and <code>y</code> properties of the specified <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Scale">Scale</a></code> or <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a></code> constructor to the properties of this constructor by assigning its <code>x</code> property to the <code>x1</code> and <code>x2</code> properties of this constructor and its <code>y</code> property to the <code>y1</code> and <code>y2</code> properties of this constructor.</td>
    </tr>
    <tr>
        <td><div align="center">Vector2 pair</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a>} first</code>
                                <br>
                                <code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a>} second</code></div></td>
        <td>Assigns the <code>x</code> and <code>y</code> properties of two specified <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a></code> constructors by assigning the <code>x</code> and <code>y</code> properties of the first constructor to the <code>x1</code> and <code>y1</code> properties of this constructor and the <code>x</code> and <code>y</code> properties of the second constructor to the to the <code>x1</code> and <code>y2</code> properies of this constructor.</td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{void|undefined}</code></div></td>
        <td>Non-functional construction which assigns <code>{undefined}</code> to all of <code>x1</code>, <code>y1</code>, <code>x2</code> and <code>y2</code> properties.</td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>{<b>Vector4</b>} other</code></div></td>
        <td>Assigns the <code>x1</code>, <code>y1</code>, <code>x2</code> and <code>y2</code> properties of the specified <code><b>Vector4</b></code> constructor to the properties of this constructor.</td>
    </tr>
</table>
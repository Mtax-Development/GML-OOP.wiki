<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>value1?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Overview#data-type-listing">real</a>[]|<a href="Scale">Scale</a>|<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>value2?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Set all values to equivalent closest integers. Numbers that are exactly half-integers will be rounded to closest even integer. The numbers used are based on what arguments are provided: 
<br>
&emsp; • None: Current constructor properties will be rounded. 
<br>
&emsp; • A single number: Will be used for both values. 
<br>
&emsp; • A single array: First two positions will be used for <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> values, respectively. 
<br>
&emsp; • A single constructor: Respective properties will be used. 
<br>
&emsp; • Two numbers: Will be used for <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> values, respectively.

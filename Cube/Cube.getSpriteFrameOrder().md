<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>sprite?</code></div></td>
        <td><div align="center"><code>{<a href="Sprite">Sprite</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">int</a>[]}</code>

<h3>Description</h3>

Return the frame order of this <code><a href="Cube">Cube</a></code> using its current or specified <a href="Sprite">Sprite</a>. Each of its sides will be represented in following order, depending on the number of frames that <a href="Sprite">Sprite</a> has: 
<br>
&emsp; • 1: Every side. 
<br>
&emsp; • 2: Top and bottom, All sides. 
<br>
&emsp; • 3: Top, Bottom, All sides. 
<br>
&emsp; • 4: Top, Bottom, Left and right, Front and back. 
<br>
&emsp; • 5: Top and bottom, Left, Front, Right, Back. 
<br>
&emsp; • 6+: Top, Bottom, Left, Front, Right, Back.

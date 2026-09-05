<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location?</code></div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>scale?</code></div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>angle?</code></div></td>
        <td><div align="center"><code>{<a href="EulerAngle">EulerAngle</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>sprite?</code></div></td>
        <td><div align="center"><code>{<a href="Sprite">Sprite</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">real</a>[+]}</code>

<h3>Description</h3>

Return an array containing nested arrays with point locations, resulting in this Shape when connected. That array is formatted differently, depending on whether location is specified. If it is, three-dimensional location data will be included through nested arrays for each side, which then contain nested arrays for each vertex. If location is not specified, flat two-dimensional location data will be returned, prepared for rendering performed by altering the world matrix. In that case, each entry will be additionally nested with data separated in the following way: 
<br>
&emsp; • <code>array[0]</code>: vertex location <code>{<a href="Overview#data-type-listing">real</a>[]}</code> 
<br>
&emsp; • <code>array[1]</code>: matrix offset from constructor location <code>{<a href="Overview#data-type-listing">real</a>[]}</code> 
<br>
&emsp; • <code>array[2]</code>: matrix rotation <code>{<a href="Overview#data-type-listing">real</a>[]}</code>

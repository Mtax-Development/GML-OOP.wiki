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
<code>{<a href="Overview#data-type-listing">any</a>[+]} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return an array containg rendering data for each vertex resulting in this Shape, consisting of its primitive type, location and UV of each vertex, using its current data or temporarily replaced parts. Data will be represented at following array positions: 
<br>
&emsp; • <code>array[0]</code>: primitive type <code>{<a href="Overview#data-type-listing">constant</a>:pr_*}</code> 
<br>
&emsp; • <code>array[1]</code>: vertex locations <code>{<a href="Overview#data-type-listing">real</a>[+]}</code> 
<br>
&emsp; • <code>array[2]</code>: texture data <code>{<a href="Overview#data-type-listing">any</a>[+]}</code>

<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>frame?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">int</a>[]|<a href="Overview#data-type-listing">all</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>full?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Vector4">Vector4</a>|<a href="Overview#data-type-listing">real</a>[8]|[]} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the UV coordinates for the location of the specified frames of this <code><a href="Sprite">Sprite</a></code> on its texture page. They will be returned as an <a href="Vector4">Vector4</a> if the full information is not specified. Otherwise, an array with 8 elements will be returned to include information about fully transparent pixels excluded from its texture page during compiling. These entries will be nested if information for multiple frames was specified. The data of full information is represented at following array positions: 
<br>
&emsp; • <code>array[0]</code>: UV left <code>{<a href="Overview#data-type-listing">real</a>}</code> 
<br>
&emsp; • <code>array[1]</code>: UV top <code>{<a href="Overview#data-type-listing">real</a>}</code> 
<br>
&emsp; • <code>array[2]</code>: UV right <code>{<a href="Overview#data-type-listing">real</a>}</code> 
<br>
&emsp; • <code>array[3]</code>: UV bottom <code>{<a href="Overview#data-type-listing">real</a>}</code> 
<br>
&emsp; • <code>array[4]</code>: pixels trimmed from left edge <code>{<a href="Overview#data-type-listing">int</a>}</code> 
<br>
&emsp; • <code>array[5]</code>: pixels trimmed from top edge <code>{<a href="Overview#data-type-listing">int</a>}</code> 
<br>
&emsp; • <code>array[6]</code>: x percentage of pixels remaining after trimming <code>{<a href="Overview#data-type-listing">real</a>}</code> 
<br>
&emsp; • <code>array[7]</code>: y percentage of pixels remaining after trimming <code>{<a href="Overview#data-type-listing">real</a>}</code>

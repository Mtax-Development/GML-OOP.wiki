<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location?</code></div></td>
        <td><div align="center"><code>{<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>radius?</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>fill_color?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color2">Color2</a>|<a href="Color4">Color4</a>|[<a href="Overview#data-type-listing">int</a>:color,</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>fill_alpha?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>outline_size?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>outline_color?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color2">Color2</a>|<a href="Color4">Color4</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>outline_alpha?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>precision?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:divisibleBy4}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>outline?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>|<a href="Overview#data-type-listing">all</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">any</a>[+]} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return an array containg rendering data for each vertex resulting in this Shape, consisting of its primitive type, location, color and alpha value, based on the data of this constructor or its specified replaced parts. Up to two nested values will be returned in that array, depending on whether it was specified to return only data for outline, not return it and use only fill instead, or to contain all of this data. Each will be represented at following array positions, nested in the primary array: 
<br>
&emsp; • <code>array[0]</code>: primitive type <code>{<a href="Overview#data-type-listing">constant</a>:pr_*}</code> 
<br>
&emsp; • <code>array[1]</code>: vertex data <code>{<a href="Overview#data-type-listing">any</a>[]}</code> 
<br>
&emsp; • <code>array[1]</code>[0]: location <code>{<a href="Overview#data-type-listing">real</a>[]}</code> 
<br>
&emsp; • <code>array[1]</code>[1]: color <code>{<a href="Overview#data-type-listing">int</a>:color}</code> 
<br>
&emsp; • <code>array[1]</code>[2]: alpha <code>{<a href="Overview#data-type-listing">real</a>}</code>

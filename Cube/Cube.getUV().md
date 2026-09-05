<h3>Arguments</h3>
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
    <tr>
        <td><div align="center"><code>normalizeToFrame?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">any</a>[+]}</code>

<h3>Description</h3>

Return the UV coordinates for every vertex of each <a href="Sprite">Sprite</a> frame used by this Shape, along with pointers to respective texture. If specified, UV values will be normalized to <a href="Sprite">Sprite</a> frames of each pointer, instead of entire texture page, so its top-left corner will be treated as 0 and bottom-right corner as 1. An array will be returned, containing data for every side, nested in arrays with data then represented at following array positions: 
<br>
&emsp; • <code>array[0]</code>: <a href="Sprite">Sprite</a> frame texture <code>{<a href="Overview#data-type-listing">pointer</a>}</code> 
<br>
&emsp; • <code>array[1]</code>: UV coordinates <code>{<a href="Overview#data-type-listing">real</a>[]}</code> 
<br>
&emsp; • <code>array[1]</code>[0]: U coordinate <code>{<a href="Overview#data-type-listing">real</a>[]}</code> 
<br>
&emsp; • <code>array[1]</code>[1]: V coordinate <code>{<a href="Overview#data-type-listing">real</a>[]}</code>

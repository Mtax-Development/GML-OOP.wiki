<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>location</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>radius</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">real</a>|<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the sum of numerical values found in cells within the specified disk of this <code><a href="Grid">Grid</a></code>. Strings containing only numbers will also be included. Other values will be ignored. If this <code><a href="Grid">Grid</a></code> does not exist or the disk contains no values that can be summed, <code>{<a href="Overview#data-type-listing">undefined</a>}</code> will be returned.

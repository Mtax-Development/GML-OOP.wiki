<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>value</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>}</code></div></td>
        <td><div align="center">No</div></td>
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
<code>{<a href="Vector2">Vector2</a>|<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Get the location of a cell containing the specified value in the specified disk of this <code><a href="Grid">Grid</a></code>. Returns <code>{<a href="Overview#data-type-listing">undefined</a>}</code> if this <code><a href="Grid">Grid</a></code> or the specified value does not exist.

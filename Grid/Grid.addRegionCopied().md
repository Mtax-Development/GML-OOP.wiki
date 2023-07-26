<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>target</code></div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>source</code></div></td>
        <td><div align="center"><code>{<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>other?</code></div></td>
        <td><div align="center"><code>{<a href="Grid">Grid</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Copy values of cells from the specified region of this or specified other <code><a href="Grid">Grid</a></code> and add them to values of cells in the region of the same <code><a href="Grid#properties">size</a></code> in this <code><a href="Grid">Grid</a></code>, starting from the specified target location. The value will be replaced if it is not the same type as the one already existing in the cell.

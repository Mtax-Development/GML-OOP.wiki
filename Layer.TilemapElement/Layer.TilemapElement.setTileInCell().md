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
        <td><div align="center"><code>tiledata?</code></div></td>
        <td><div align="center"><code>{<a href="Layer">Layer</a>.<a href="Layer.TilemapElement">TilemapElement</a>.<a href="Layer.TilemapElement.TileData">TileData</a>|<a href="Overview#data-type-listing">int</a>:tiledata}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">bool</a>}</code>

<h3>Description</h3>

Set the Tile at the specified cell to a Tile referred to by the specified <a href="Layer.TilemapElement.TileData">Tile Data</a> and return a boolean for confirmation whether the operation was a success or not. If <a href="Layer.TilemapElement.TileData">Tile Data</a> is not provided or 0 is provided in its place, the cell will be cleared.

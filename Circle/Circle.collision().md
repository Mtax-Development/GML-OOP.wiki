<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>object</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:object|<a href="Overview#data-type-listing">int</a>:instance}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>precise?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>excludedInstance?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:instance}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>list?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>|<a href="List">List</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>listOrdered?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">noone</a>|<a href="List">List</a>}</code>

<h3>Description</h3>

Check for a collision within this Shape with instances of the specified object. Returns the ID of a single colliding instance or <code>{<a href="Overview#data-type-listing">noone</a>}</code>. If <a href="List">List</a> use is specified, a <a href="List">List</a> will be returned instead, either empty or containing IDs of the colliding instances. The additions to that <a href="List">List</a> can be ordered by distance from the center of the Shape if specified.

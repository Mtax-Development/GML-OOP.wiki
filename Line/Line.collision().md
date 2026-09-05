<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>object</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:object|<a href="Overview#data-type-listing">handle</a>:instance}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>precise?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>excludedInstance?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:instance}</code></div></td>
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
<code>{<a href="Overview#data-type-listing">handle</a>:<a href="Overview#data-type-listing">int</a>|<a href="List">List</a>}</code>

<h3>Description</h3>

Check for the presence of precise colision masks or bounding boxes of all instances of the specified object or a single specified instance. An ID of any matching instance or <code>{<a href="Overview#data-type-listing">noone</a>}</code> will be returned, unless specified to return them in a <a href="List">List</a>, in which case any matching IDs will be added at the end of it. These additions can be pecified to be ordered by distance from the center of this Shape. An instance can be specified to exclude it from the result. 
<br>
<br>
<b>NOTE:</b> The <code><a href="Line#properties">size</a></code> of this shape will be treated as 1 for this operation.

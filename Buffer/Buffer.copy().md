<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>other</code></div></td>
        <td><div align="center"><code>{<a href="Buffer">Buffer</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>size?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">all</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>other_offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Copy all data or its segment from other <code><a href="Buffer">Buffer</a></code> to this one. Byte offset can be specified for both <code><a href="Buffer">Buffer</a></code>s to have the operation start at it and continue until the reaching the end of either the specified segment or of that <code><a href="Buffer">Buffer</a></code>.

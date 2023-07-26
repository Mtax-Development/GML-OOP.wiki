<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>surface</code></div></td>
        <td><div align="center"><code>{<a href="Surface">Surface</a>|<a href="Overview#data-type-listing">int</a>:surface}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>offset?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>modulo?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Copy information from the specified <a href="Surface">Surface</a> to this <code><a href="Buffer">Buffer</a></code>. A byte offset can be specified for where the operation will start. For this operation, this <code><a href="Buffer">Buffer</a></code> should be of Grow type with alignment of 1 byte.

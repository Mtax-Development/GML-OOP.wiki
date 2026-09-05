<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>source</code></div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>target</code></div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>upVector?</code></div></td>
        <td><div align="center"><code>{<a href="Vector3">Vector3</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Camera">Camera</a>.<a href="Camera.ViewMatrix">ViewMatrix</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Create and assign to this <code><a href="Camera">Camera</a></code> the second of matrices needed to display graphics, the view matrix. It contains specified location from where this <code><a href="Camera">Camera</a></code> is heading towards the location it points to, both oriented around the specified upward vector.

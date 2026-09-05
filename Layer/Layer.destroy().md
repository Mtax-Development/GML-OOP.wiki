<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>forceDestruction?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Remove the internal information from the memory. If there are persistent instances bound to this <code><a href="Layer">Layer</a></code>, they will not be destroyed, unless the destruction is forced, but all Data Structures of this <code><a href="Layer">Layer</a></code> will be destroyed in either case.

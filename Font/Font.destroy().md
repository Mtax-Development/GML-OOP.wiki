<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>forceAssetDeletion</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Remove the internal information from the memory if this <code><a href="Font">Font</a></code> is not an asset <code><a href="Font">Font</a></code> or if is and the asset deletion was forced. A destroyed asset <code><a href="Font">Font</a></code> will be remain unusable until the application is shut down completely and then started again.

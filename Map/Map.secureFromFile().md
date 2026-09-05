<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>path</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>:path}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">int</a>}</code>

<h3>Description</h3>

Deobfuscate a <code><a href="Map">Map</a></code> that was previously obfuscated and fingeprinted for this for the specific device executing the application at that time, from its local storage. Arrays will be loaded as DS <a href="List">List</a>s. <code><a href="Map#properties">ID</a></code> of this <code><a href="Map">Map</a></code> will be returned or -1 if the operation failed.

<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>target</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:instance|<a href="Overview#data-type-listing">handle</a>:object|<a href="Overview#data-type-listing">all</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Destroy the specified or all instances or objects of this <code><a href="Layer">Layer</a></code>. If <code>{<a href="Overview#data-type-listing">all</a>}</code> is specified, the instances will be destroyed instantly. Otherwise, they will remain until the next application frame.

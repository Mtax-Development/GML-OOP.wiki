<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>size</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>value_default?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Set the number of elements in the array to the specified one. If the specified size is lower than current, values from the end will be removed. If the specified size is higher than current, values in new positions will be set to the specified default value or <code>{<a href="Overview#data-type-listing">undefined</a>}</code> if unspecified.

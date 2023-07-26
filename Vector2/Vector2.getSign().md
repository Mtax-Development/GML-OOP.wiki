<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>booleanSign?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Vector2">Vector2</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return a <code><a href="Vector2">Vector2</a></code> with each respective value representing the sign of the number: -1 for a negative number, 0 for itself and 1 for a positive number. If the result is specified to be returned as the boolean sign, -1 will be set for 0 as well.

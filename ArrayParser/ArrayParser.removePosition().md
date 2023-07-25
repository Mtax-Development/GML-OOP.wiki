<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>position?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>count?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">any</a>|<a href="Overview#data-type-listing">any</a>[]|<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Remove any number of values from the arraystarting from the specified position and return them. If multiple values were successfully removed, they will be returned in an array. If no values were removed, <code>{<a href="Overview#data-type-listing">undefined</a>}</code> will be returned.

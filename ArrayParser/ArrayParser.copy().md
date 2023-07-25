<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>source</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>[]|<a href="ArrayParser">ArrayParser</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>target_position?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>source_position?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>count?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>condition_copy?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>condition_execute?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Copy to the array the specfied number of elements or all of them from the specified position in the source array to the specified target position or the beginning of either array if unspecified. If the specified target position is negative, the values will be copied to that absolute position of the target backwards. If the specified number of values to copy from the source is negative, these values will be copied backwards from the end of source. Values at already occupied positions will be overwritten. Positions exceeding the target array size will have their value set to <code>{<a href="Overview#data-type-listing">undefined</a>}</code> if values were not copied into them. Condition functions can be specified and provided each candidate value as the only argument. That candidate value will be copied only if the specified functions return true. The execution stops if the second condition function is specified and returns false.

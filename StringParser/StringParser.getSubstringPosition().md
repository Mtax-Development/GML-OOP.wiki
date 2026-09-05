<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>substring</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>:<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>startFromEnd?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>startPosition?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>count?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">all</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">int</a>[]|<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the first position of a substring instance in a string, a specific number of them in an array, or all of them, starting from the start or end of the string, or specified offset from either. Positions will equal the position of the first character of the substring, always counting from the start of the string. If the string does not contain the specified substring, <code>{<a href="Overview#data-type-listing">undefined</a>}</code> will be returned.

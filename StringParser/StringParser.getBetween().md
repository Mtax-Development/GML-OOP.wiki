<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>token_start?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>token_end?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>token_ignore?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>|<a href="Overview#data-type-listing">string</a>[]}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>include_tokens?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">string</a>|<a href="Overview#data-type-listing">string</a>[]}</code>

<h3>Description</h3>

Return a part of the string between two specified substrings or the start or the end of the string, excluding parts containing the specified ignored substring. If the result contains more than one of parts, they will be returned in an array. An empty string will be returned if it contains no parts. Used start and end of parts can be specified to be added back to them.

<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>separator</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>:<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>parse_part?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>|con<a href="Overview#data-type-listing">struct</a>or:<a href="StringParser">StringParser</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">string</a>|<a href="StringParser">StringParser</a>|<a href="StringParser">StringParser</a>[]|<a href="Overview#data-type-listing">any</a>[]}</code>

<h3>Description</h3>

Create multiple strings divided by the specified separator and return them in an array. Parts of the string can be parsed after separating them and returned as a <code>{<a href="StringParser">StringParser</a>}</code> if specified as such or by the specified function, which will be provided each string part as its only argument. The value of this parser will be set to a string part for the duration of each execution only. If the separator is not present, a single unseparated string is returned or <code>{<a href="Overview#data-type-listing">self</a>}</code> if the <code>{<a href="StringParser">StringParser</a>}</code> was specified for parsing.

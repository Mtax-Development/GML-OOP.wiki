<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>decimalDotCount?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Overview#data-type-listing">noone</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">real</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Return the string as a number if it contains numerical characters. A counter for the dot character can be specified to treat all remaining number characters as decimal places after that many dot characters were found in the string. Specifying it as 0 will treat the entire number as decimal. Specifying it as <code>{<a href="Overview#data-type-listing">noone</a>}</code> will treat the entire number as integer.

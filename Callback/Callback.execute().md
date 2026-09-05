<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>condition?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>scope?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:instance|<a href="Overview#data-type-listing">struct</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">any</a>|<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Execute all functions and methods of this constructor in their order by providing them their respective arguments, if any. This execution can be additionally controlled by specifying a condition to prevent the operation when that condition is not fulfilled.

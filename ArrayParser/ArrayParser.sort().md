<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>order</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>|<a href="Overview#data-type-listing">function</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Sort the values in the array in the specified order. The order can be specified as <code>{<a href="Overview#data-type-listing">bool</a>}</code> for ascending order or as a sorting <code>{<a href="Overview#data-type-listing">function</a>}</code>. If ordering is specified as <code>{<a href="Overview#data-type-listing">bool</a>}</code>, the sorting will work properly only when all array values are either numbers or strings. If ordering is specified as a <code>{<a href="Overview#data-type-listing">function</a>}</code>, it has to accept two arguments, which are to be used to comapre every element of the array with each other in pairs, then return a number, which is 0 for equality and negative or positive value for such respective comparison result.

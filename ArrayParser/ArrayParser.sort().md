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

Sort the values in the array in the specified order, in a way depending on the type of sorting specified: 
<br>
&emsp; • <code>{<a href="Overview#data-type-listing">bool</a>}</code>: True for ascending and false for descending. All array values should be either numbers or strings. 
<br>
&emsp; • <code>{<a href="Overview#data-type-listing">function</a>}</code>: The specified function must accept two arguments to compare every value in the array with each other in pairs, then return the result as a number with following meanings: 
<br>
&emsp; • 0: both values are equal. 
<br>
&emsp; • A negative number: first argument before second one. 
<br>
&emsp; • A positive number: second argument before first one.

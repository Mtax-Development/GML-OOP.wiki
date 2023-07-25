<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>reducer</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>initial_value?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>argument?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">any</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Execute a function to compare each value in the array with the previous return value and return the final of these values. The comparison starts from either the specified initial value or the first value of the array. The following arguments will be provided to the function and can be accessed in it by using their name or the argument array: 
<br>
&emsp; • argument[0]: _value_previous <code>{<a href="Overview#data-type-listing">any</a>}</code> 
<br>
&emsp; • argument[1]: _value_current <code>{<a href="Overview#data-type-listing">any</a>}</code> 
<br>
&emsp; • argument[2]: _i <code>{<a href="Overview#data-type-listing">int</a>}</code> 
<br>
&emsp; • argument[3]: _argument <code>{<a href="Overview#data-type-listing">any</a>}</code>

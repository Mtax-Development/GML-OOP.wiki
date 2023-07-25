<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>function</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>argument?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">any</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>readOnly?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>orderAscending?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">any</a>[]}</code>

<h3>Description</h3>

Execute a function once for each element in this Data Structure. It can be treated as read-only for this operation, in which case it will be performed solely on its copy and the original will not be modified in order to read the values. The values will be iterated through starting from the ones with the highest priority, unless ascending order is specified. The following arguments will be provided to the function and can be accessed in it by using their name or the argument array: 
<br>
&emsp; • argument[0]: _i <code>{<a href="Overview#data-type-listing">int</a>}</code> 
<br>
&emsp; • argument[1]: _value <code>{<a href="Overview#data-type-listing">any</a>}</code> 
<br>
&emsp; • argument[2]: _argument <code>{<a href="Overview#data-type-listing">any</a>}</code>

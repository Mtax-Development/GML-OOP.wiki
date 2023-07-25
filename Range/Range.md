<h3>Description</h3>
Constructs a container for two-value numeric <b>Range</b> with different numbers.
<br>
<br>
This container assists in operations on two numbers related to each other and provided values contained within or scaled by their difference. Usually, the minimum number is expected to be lower than the maximum number, and they are not meant equal each other, as using a single number instead of a constructor is sufficient. The boundary created by two numbers of the range is inclusive, meaning numbers equal to either of them are treated as being within that range, unless it is possible to specify otherwise.
<br>
<br>
<a href="RangedValue">RangedValue</a> is a similar container, which manages its value around a range of two numbers.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center">Garbage Collection</div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>

<h3>Properties</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">minimum</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center">maximum</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Arguments</b></div></td>
    </tr>
    <tr>
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>minimum {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>maximum {<a href="Overview#data-type-listing">real</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Range</b>}</code></div></td>
    </tr>
</table>

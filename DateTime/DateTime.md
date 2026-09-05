<h3>Description</h3>
Constructs a Container representing date and time.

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
        <td><div align="center">ID</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:datetime}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">year</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">month</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">week</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">day</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">hour</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">minute</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">second</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Construction types</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Arguments</b></div></td>
        <td><div align="center"><b>Argument note</b></div></td>
    </tr>
    <tr>
        <td><div align="center">New constructor</div></td>
        <td><div align="center"><code>year {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>month {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>day {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>hour? {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>minute? {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>second? {<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">From one array</div></td>
        <td><div align="center"><code>array {<a href="Overview#data-type-listing">int</a>[]}</code></div></td>
        <td><div align="center">Array elements will be applied in the following order:[year, month?, day?, hour?, minute?, second?]</div></td>
    </tr>
    <tr>
        <td><div align="center">From two arrays</div></td>
        <td><div align="center"><code>date {<a href="Overview#data-type-listing">int</a>[]}</code>
                                <br>
                                <code>time {<a href="Overview#data-type-listing">int</a>[]}</code></div></td>
        <td><div align="center">Array elements will be applied in the following order:[year, month, day], [hour, minute, second?]</div></td>
    </tr>
    <tr>
        <td><div align="center">Wrapper</div></td>
        <td><div align="center"><code>datetime {<a href="Overview#data-type-listing">real</a>:datetime}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>DateTime</b>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
</table>

<h3>Description</h3>
Constructs an <b>Audio</b> Resource used to play sounds.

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
        <td><div align="center"><b>Default</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">ID</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:audio}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">priority</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">offset</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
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
        <td><div align="center"><code>audio {<a href="Overview#data-type-listing">handle</a>:audio}</code>
                                <br>
                                <code>priority? {<a href="Overview#data-type-listing">int</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Audio</b>}</code></div></td>
    </tr>
</table>

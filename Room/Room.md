<h3>Description</h3>
Constructs a <b>Room</b> Resource used to group and execute other Resources.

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
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:room}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">name</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center"><code>"undefined"</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">persistent</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">size</div></td>
        <td><div align="center"><code><a href="Vector2">Vector2</a></code></div></td>
        <td><div align="center"><code>Vector2(0, 0)</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">addedInstances</div></td>
        <td><div align="center"><code>{<b>Room</b>.<a href="Room.AddedInstance">AddedInstance</a>[]}</code></div></td>
        <td><div align="center"><code>[]</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">visited</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">persistenceOnVisit</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">previousRoom</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:room}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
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
        <td><div align="center"><code>size? {<a href="Vector2">Vector2</a>}</code>
                                <br>
                                <code>persistent? {<a href="Overview#data-type-listing">bool</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Wrapper</div></td>
        <td><div align="center"><code>other {<a href="Overview#data-type-listing">handle</a>:room}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Room</b>}</code></div></td>
    </tr>
</table>

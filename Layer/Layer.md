<h3>Description</h3>
Constructs a <b>Layer</b> Resource, used to group graphical elements and sort their rendering depth.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><b>Layer</b>.<a href="Layer.destroy()">destroy()</a></code></div></td>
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
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:layer}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">name</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">depth</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">location</div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center"><code>Vector2(0, 0)</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">speed</div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center"><code>Vector2(0, 0)</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">visible</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>true</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">instancesPaused</div></td>
        <td><div align="center"><code>{<a href="Shader">Shader</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">shader</div></td>
        <td><div align="center"><code>{<a href="Shader">Shader</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">function_drawBegin</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">function_drawEnd</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">function</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">instanceList</div></td>
        <td><div align="center"><code>{<a href="List">List</a>}</code></div></td>
        <td><div align="center"><code>List()</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">spriteList</div></td>
        <td><div align="center"><code>{<a href="List">List</a>}</code></div></td>
        <td><div align="center"><code>List()</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">backgroundList</div></td>
        <td><div align="center"><code>{<a href="List">List</a>}</code></div></td>
        <td><div align="center"><code>List()</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">tilemapList</div></td>
        <td><div align="center"><code>{<a href="List">List</a>}</code></div></td>
        <td><div align="center"><code>List()</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">particleSystemList</div></td>
        <td><div align="center"><code>{<a href="List">List</a>}</code></div></td>
        <td><div align="center"><code>List()</code></div></td>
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
        <td><div align="center"><code>depth {<a href="Overview#data-type-listing">int</a>}</code>
                                <br>
                                <code>name? {<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Wrapper</div></td>
        <td><div align="center"><code>name {<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center"></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Layer</b>}</code>
                                <br>
                                <code>name? {<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center">Information about object instances will not be copied.</div></td>
    </tr>
</table>

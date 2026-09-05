<h3>Description</h3>
Constructs a <b>Camera</b> Resource, used to project part of a three-dimensional scene.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><b>Camera</b>.<a href="Camera.destroy()">destroy()</a></code></div></td>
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
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:camera}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">projectionMatrix</div></td>
        <td><div align="center"><code>{<b>Camera</b>.<a href="Camera.OrtographicProjectionMatrix">OrtographicProjectionMatrix</a>|<b>Camera</b>.<a href="Camera.PerspectiveProjectionMatrix">PerspectiveProjectionMatrix</a>|<b>Camera</b>.<a href="Camera.PerspectiveFieldOfViewProjectionMatrix">PerspectiveFieldOfViewProjectionMatrix</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">viewMatrix</div></td>
        <td><div align="center"><code>{<b>Camera</b>.<a href="Camera.ViewMatrix">ViewMatrix</a>}</code></div></td>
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
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Wrapper</div></td>
        <td><div align="center"><code>name {<a href="Overview#data-type-listing">int</a>:camera}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Camera</b>}</code></div></td>
    </tr>
</table>

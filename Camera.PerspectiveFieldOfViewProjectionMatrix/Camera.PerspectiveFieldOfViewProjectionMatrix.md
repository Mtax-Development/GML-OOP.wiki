<h3>Description</h3>
Constructs a matrix supplying the <a href="Camera">Camera</a> with three-dimensional projection using configurable field of view.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><a href="Camera">Camera</a>.<b>PerspectiveFieldOfViewProjectionMatrix</b>.<a href="Camera.PerspectiveFieldOfViewProjectionMatrix.destroy()">destroy()</a></code></div></td>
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
        <td><div align="center">parent</div></td>
        <td><div align="center"><code>{<a href="Camera">Camera</a>}</code></div></td>
        <td><div align="center"><code>other</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">ID</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">fieldOfView</div></td>
        <td><div align="center"><code>{<a href="Angle">Angle</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">aspectRatio</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">clippingPlane</div></td>
        <td><div align="center"><code>{<a href="Range">Range</a>}</code></div></td>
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
        <td><div align="center">New element</div></td>
        <td><div align="center"><code>fieldOfView {<a href="Angle">Angle</a>}</code>
                                <br>
                                <code>aspectRatio {<a href="Overview#data-type-listing">real</a>}</code>
                                <br>
                                <code>clipping<a href="Plane">Plane</a> {<a href="Range">Range</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<a href="Camera">Camera</a>.<b>PerspectiveFieldOfViewProjectionMatrix</b>}</code></div></td>
    </tr>
</table>

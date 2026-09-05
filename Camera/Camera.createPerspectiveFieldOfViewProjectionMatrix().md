<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>fieldOfView</code></div></td>
        <td><div align="center"><code>{<a href="Angle">Angle</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>aspectRatio</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>clippingPlane</code></div></td>
        <td><div align="center"><code>{<a href="Range">Range</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Camera">Camera</a>.<a href="Camera.PerspectiveFieldOfViewProjectionMatrix">PerspectiveFieldOfViewProjectionMatrix</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Create and assign to this <code><a href="Camera">Camera</a></code> the first of matrices needed to display graphics, the projection matrix. This projection contains perspective information. Specified values change how much of the scene is fit into the projection, according to field of view <a href="Angle">Angle</a> affecting how wide the view is, aspect ratio stretching either dimension of rendering result and a clipping plane cutting out graphics outside of it.

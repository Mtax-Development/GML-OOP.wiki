<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>speed</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Range">Range</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>speed_increase?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>speed_wiggle?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Set the movement speed properties of particles of this <a href="ParticleType">Particle Type</a> to change amount of distance it moves through towards its <code><a href="ParticleType#properties">direction</a></code> each update of its <a href="Layer.ParticleSystem">Particle System</a>. This change affects only new particles.

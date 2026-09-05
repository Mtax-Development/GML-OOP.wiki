<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>type</code></div></td>
        <td><div align="center"><code>{<a href="ParticleType">ParticleType</a>}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>number?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Set the death stream properties of particles of this <a href="ParticleType">Particle Type</a>, which will cause them to create the specified number of particles of a different <a href="ParticleType">Particle Type</a> once when their <code><a href="ParticleType#properties">life</a></code> time ends. This change affects both new and existing particles.

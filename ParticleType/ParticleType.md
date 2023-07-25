<h3>Description</h3>
Constructs a <a href="ParticleType">Particle Type</a> resource storing particle configuration for creation within <a href="Layer.ParticleSystem">Particle System</a>s.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><b>ParticleType</b>.<a href="ParticleType.destroy()">destroy()</a></code></div></td>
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
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:particleType}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">shape</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_shape.htm">pt_shape_*</a>}</code></div></td>
        <td><div align="center"><code>pt_shape_pixel</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">sprite</div></td>
        <td><div align="center"><code>{<a href="Sprite">Sprite</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">sprite_animate</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">sprite_matchAnimation</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">sprite_randomize</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">scale</div></td>
        <td><div align="center"><code>{<a href="Scale">Scale</a>}</code></div></td>
        <td><div align="center"><code>Scale(1, 1)</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">size</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Range">Range</a>}</code></div></td>
        <td><div align="center"><code>1</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">size_increase</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">size_wiggle</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">speed</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Range">Range</a>}</code></div></td>
        <td><div align="center"><code>1</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">speed_increase</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">speed_wiggle</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">direction</div></td>
        <td><div align="center"><code>{<a href="Angle">Angle</a>|<a href="Range">Range</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">direction_increase</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">direction_wiggle</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">angle</div></td>
        <td><div align="center"><code>{<a href="Angle">Angle</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">angle_increase</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">angle_wiggle</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">angle_relative</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">gravity</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">gravity_direction</div></td>
        <td><div align="center"><code>{<a href="Angle">Angle</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">color</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:color|<a href="Color2">Color2</a>|<a href="Color3">Color3</a>}</code></div></td>
        <td><div align="center"><code>100</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">color_type</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>}</code></div></td>
        <td><div align="center"><code>false</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">blend_additive</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>c_white</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">alpha</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>[]}</code></div></td>
        <td><div align="center"><code>color</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">life</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>|<a href="Range">Range</a>}</code></div></td>
        <td><div align="center"><code>[1, undefined, undefined]</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">step_type</div></td>
        <td><div align="center"><code>{<b>ParticleType</b>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">step_number</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">death_type</div></td>
        <td><div align="center"><code>{<b>ParticleType</b>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">death_number</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"><code>0</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
</table>

<h3>Events</h3>
<table>
    <tr>
        <td><div align="center"><b>Pre-execution</b></div></td>
        <td><div align="center"><b>Post-execution</b></div></td>
    </tr>
    <tr>
        <td><div align="center">beforeCreation</div></td>
        <td><div align="center">afterCreation</div></td>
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
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>ParticleType</b>}</code></div></td>
    </tr>
</table>

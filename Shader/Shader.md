<h3>Description</h3>
Constructs a <b>Shader</b> resource used to alter drawing.
<br>
<br>
As <b>Shader</b> programs are written in their own languages, GameMaker Language makes use of several systems to communicate with them. Example of such are ones used to communicate with variables within the <b>Shader</b> code to manage uniforms and samplers. After being read, last received information will be added to an appropriate <code>{<a href="Overview#data-type-listing">struct</a>}</code> in this constructor for later reading, each in a newly created property named with the exact name of the variable inside the <b>Shader</b> code.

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
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:shader}</code></div></td>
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
        <td><div align="center">compiled</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">None</div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">uniform</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">struct</a>}</code></div></td>
        <td><div align="center"><code>{}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">sampler</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">struct</a>}</code></div></td>
        <td><div align="center"><code>{}</code></div></td>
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
        <td><div align="center">beforeActivation</div></td>
        <td><div align="center">afterActivation</div></td>
    </tr>
    <tr>
        <td><div align="center">beforeDeactivation</div></td>
        <td><div align="center">afterDeactivation</div></td>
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
        <td><div align="center"><code>shader {<a href="Overview#data-type-listing">int</a>:shader}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Shader</b>}</code></div></td>
    </tr>
</table>

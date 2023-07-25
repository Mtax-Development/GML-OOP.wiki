<h3>Description</h3>
Constructs a <b>Surface</b> resource, a separate canvas for graphics rendering.
<br>
<br>
This is a volatile graphical resource with numerous reasons due to which it can be automatically cleared from the memory. This constructor applies several mechanisms attempting to reduce the impact of that. The application will not crash and a replacement will be created and cleared. In such case, an <a href="ErrorReport">ErrorReport</a> will be created and depending on the setup, an incorrect render might occur. It is ideal to render the <b>Surface</b> during the frame it was created or setup it in a way which minimizes the chance of invalid operations occurring, such as through the use of the <a href="Overview#event-system">Event system</a> to prepare render anew immediately after recreation.

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><b>Surface</b>.<a href="Surface.destroy()">destroy()</a></code></div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>

<h3>Properties</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
    </tr>
    <tr>
        <td><div align="center">ID</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>:surface}</code></div></td>
        <td><div align="center">No</div></td>
    </tr>
    <tr>
        <td><div align="center">size</div></td>
        <td><div align="center"><code>{<a href="Vector2">Vector2</a>}</code></div></td>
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
    <tr>
        <td><div align="center">beforeActivation</div></td>
        <td><div align="center">afterActivation</div></td>
    </tr>
    <tr>
        <td><div align="center">beforeDeactivation</div></td>
        <td><div align="center">afterDeactivation</div></td>
    </tr>
    <tr>
        <td><div align="center">beforeRender</div></td>
        <td><div align="center">afterRender</div></td>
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
        <td><div align="center"><code>size {<a href="Vector2">Vector2</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Wrapper</div></td>
        <td><div align="center"><code>surface {<a href="Overview#data-type-listing">int</a>:surface}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Empty</div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">void</a>|<a href="Overview#data-type-listing">undefined</a>}</code></div></td>
    </tr>
    <tr>
        <td><div align="center">Constructor copy</div></td>
        <td><div align="center"><code>other {<b>Surface</b>}</code></div></td>
    </tr>
</table>

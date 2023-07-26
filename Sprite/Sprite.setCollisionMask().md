<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>boundaryMode?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_set_bbox_mode.htm">bboxmode_*</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>boundaryType?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">constant</a>:<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_collision_mask.htm">bboxkind_*</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>boundary?</code></div></td>
        <td><div align="center"><code>{<a href="Vector4">Vector4</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>alphaTolerance?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>separateMasks?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Set the collision mask properties of this <code><a href="Sprite">Sprite</a></code>. Applicable only if this <code><a href="Sprite">Sprite</a></code> was created during the runtime. The boundary is calculated differently depending on its mode: 
<br>
&emsp; • The boundary itself has to be specified only if the manual mode is used. 
<br>
&emsp; • Alpha tolerance has to be specified only if the mode is not Full Image and will be used to ignore pixels which have the alpha value that equal or exceed it. A separate mask can be created for each frame of this <code><a href="Sprite">Sprite</a></code>, which can be used if their shape or alpha values are to affect the collision mask.

This page describes how the development of <b>GML-OOP</b> can be affected by its users.
<hr>

<h3>Task contribution</h3>
Currently, this project does not accept direct code contributions and therefore has no guidelines for creating such. However, help is welcome with aspects listed in the table below. To offer help, please contact the project author directly through one of methods listed on their <a href="https://github.com/Mtax-Development">profile</a>. Contributions integrated into this repository will be noted in the <a href="https://github.com/Mtax-Development/GML-OOP/graphs/contributors">contribution graph</a> and the <a href="https://github.com/Mtax-Development/GML-OOP/blob/master/README.md#Credits">credits</a>.
<br>
<br>
<table>
  <tr>
    <td align="center"><b>Aspect</b></td>
    <td align="center"><b>Task</b></td>
    <td align="center"><b>Requirements</b></td>
  </tr>
  <tr>
    <td>
      <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Arrow">Arrow</a>.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Arrow.render()">render()</a></code>
      <br>
      <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Circle">Circle</a>.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Circle.render()">render()</a></code>
      <br>
      <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Ellipse">Ellipse</a>.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Ellipse.render()">render()</a></code>
      <br>
      <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/RoundRectangle">RoundRectangle</a>.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/RoundRectangle.render()">render()</a></code>
      <br>
      <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Triangle">Triangle</a>.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Triangle.render()">render()</a></code>
      <br>
      </td>
    <td>Create algorithm code replacing the shape form rendering with rendering a Sprite created during the runtime of the application, like in case of <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Point">Point</a>.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Point.render()">render()</a></code>, <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Line">Line</a>.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Line.render()">render()</a></code>, <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Rectangle">Rectangle</a>.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Rectangle.render()">render()</a></code> code.</td>
    <td>
      <ul>
        <li>The algorithm is optimized enough to not cause problems in normal use.</li>
        <li>The algorithm can render the shape of look equivalent to its respective shape form drawing function built-in into GameMaker, including extreme <code>radiusx</code> and <code>radiusy</code> argument configurations of <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Drawing/Basic_Forms/draw_roundrect_ext.htm"><code>draw_roundrect_ext()</code></a>, but excluding platform differences and intentionally included improvements listed below.</li>
        <li>The algorithm is prepared to render the shape as an outline of configurable size, but unlike its respective shape form drawing function built into GameMaker, does not produce single-pixel holes in the outline.</li>
      </ul>
  </tr>
</table>

<hr>
<h3>Other ways to contribute</h3>

The users are encouraged to share their feedback and suggestions related to this project, as well as information that could ease the introduction of a wider userbase to it. One of ways to perform this is through the <a href="https://github.com/Mtax-Development/GML-OOP/discussions">Discussions</a> page in this repository. The project author is also open to <a href="https://github.com/sponsors/Mtax-Development">donations</a>.

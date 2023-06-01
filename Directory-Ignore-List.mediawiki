This page contains directory listing that can be added to the [https://git-scm.com/docs/gitignore <code>.gitignore</code>] file in the main folder of a git repository. If done so, <b>GML-OOP</b> files that have been included in a GameMaker project will be ignored while creating new commits. The main file of the GameMaker project will still expect these files to exist among the project files upon opening it, so they should either already exist in there or be imported after it is opened.

This listing also functions as a note about the version of <b>GML-OOP</b> included in the project. It is recommended to manually update it for further reference as the version of <b>GML-OOP</b> used in the project is changed. This page is updated to refer to the name of the latest <a href="https://github.com/Mtax-Development/GML-OOP/releases">Release</a> as it is released. If the included version was instead imported directly from the <a href="https://github.com/Mtax-Development/GML-OOP">repository</a>, it is recommended to replace that name with the specific <a href="https://github.com/Mtax-Development/GML-OOP/commits/master">commit reference</a>.

<h3>.gitignore</h3>
<pre>
## GML-OOP (Release 1)
# Containers
scripts/Angle/
scripts/Color2/
scripts/Color3/
scripts/Color4/
scripts/DateTime/
scripts/Range/
scripts/RangedValue/
scripts/Scale/
scripts/TextAlign/
scripts/Vector2/
scripts/Vector4/

# Data Structures
scripts/Grid/
scripts/List/
scripts/Map/
scripts/PriorityQueue/
scripts/Queue/
scripts/Stack/

# Debug
scripts/ErrorReport/

# Handlers
scripts/ArrayParser/
scripts/SpriteRenderer/
scripts/StringParser/
scripts/TextRenderer/
scripts/SurfaceRenderer/

# Resources
scripts/Buffer/
scripts/Font/
scripts/Layer/
scripts/ParticleType/
scripts/Room/
scripts/Shader/
scripts/Sprite/
scripts/Surface/

# Shapes
scripts/Arrow/
scripts/Circle/
scripts/Ellipse/
scripts/Line/
scripts/Point/
scripts/Rectangle/
scripts/RoundRectangle/
scripts/Triangle/
</pre>

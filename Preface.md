This page describes points of notice a potential user should consider before attempting to create a project using <b>GML-OOP</b>.
<hr>

<h3>Difficulty of use</h3>
This project is generally not recommended for use by beginners. While it provides a grouped overview of the possibilities of GML features in each constructor and can ease the introduction to by basing it on concepts of object-oriented programming, it needs to be noted that this is an unofficial layer put over the native code that is bound by no warranty. It is advised for the user to have the experience with the elements used in the creation of this project and therefore posses the ability to correct potential disruptions on their own.
<br>
<br>
A notable drawback responsible for hindering the accessibility of this project is the lack of its ability to provide tooltips with argument descriptions for constructor methods the way GameMaker Studio 2 does for its native functions, as there is no support for such action in the official IDE. Details for each method, including its arguments, are provided in the constructor code itself, as well as on this wiki. The project code attempts to ease this inconvenience by attempting to have consistent naming and argument ordering for similar methods across different constructors.

<hr>
<h3>Performance impact</h3>
The core of the design of this project is to provide an additional layer of code overlaying the native GameMaker Language code that is executed during the runtime. This guarantees any code written using it to take at least marginally more time to execute in comparison to an equivalent code designed solely towards optimization. The actual difference in the execution speed in projects of a big scope have not been measured yet and it should be a point of notice while attempting to create highly performant code.

<hr>
<h3>Altered workflow</h3>
Attempting to use this project to its full extent will change the way the code is written. This elevates the learning curve of the codebase of a project created using it and therefore can increase difficulty of understanding and communication for the programmers unfamiliar with this project or the ones created with it.
<br>
<br>
Constructors and their methods in general can be erroneous if a resource with the exact same name exists in the project. This necessitates extra attention to ensure that none of pre-existing or later added assets share names with the contents of <b>GML-OOP</b>.

<hr>
<h3>Intended use</h3>
<b>GML-OOP</b> was designed for the Desktop targets and was developed and tested only on Windows 10. Furthermore, this project was designed specifically for 2D applications. While it does not exclude it from being from being viable in use for projects of other types, no guarantee for stability nor other warnings are given. 

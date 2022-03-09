This page contains examples illustrating the <b>GML-OOP</b> workflow and if possible, compares them their native GML equivalents.
<hr>

<h3>Data Structure usage</h3>
This example will use a List Data Structure for a basic demonstration on how Data Structures are interacted with in <b>GML-OOP</b>.
<br>
The following code will create a List, ensure it is empty, add three numbers to it, assign one of them to a variable and destroy the List.
<br>
<h5><u>Native GML</u></h5>
<pre>
exampleList = <a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/ds_list_create.htm">ds_list_create</a>();
<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/ds_list_clear.htm">ds_list_clear</a>();
<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/ds_list_add.htm">ds_list_add</a>(5, 20, 21);
<b>var</b> listValue = exampleList[| 1];
<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/ds_list_destroy.htm">ds_list_destroy</a>();
</pre>
<h5><u>GML-OOP</u></h5>
<pre>
exampleList = <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/List">List</a>();
exampleList.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/List.add()">add</a>(5, 20, 21);
<b>var</b> listValue = exampleList.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/List.getValue()">getValue</a>(1);
exampleList = exampleList.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/List.destroy()">destroy</a>();
</pre>

The Data Structure created by a <b>GML-OOP</b> constructor can be interacted with through its methods. This is the recommended way of operating the Data Structure created by the constructor, however the reference to the actual Data Structure is held in its property in the <code>ID</code> variable and it can be still operated by the accessor (<code>exampleList.ID[| 1]</code>) and the native GML function (<code><a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/ds_list_find_value.htm">ds_list_find_value</a>(exampleList.ID, 1)</code>).
<br>
<br>
The List has been automatically cleared during the construction, but it still has to be manually destroyed when it is no longer intended to be used. Since the <a href="https://github.com/Mtax-Development/GML-OOP/wiki/List.destroy()">destroy</a>() method will always return <code>{undefined}</code>, assigning its call to the reference of its own struct will dereference it, causing the <a href="https://manual.yoyogames.com/index.htm?#t=GameMaker_Language%2FGML_Reference%2FGarbage_Collection%2FGarbage_Collection.htm">Garbage Collector</a> to clear it from the memory.

<hr>
<h3>Particle Type configuration</h3>
This example will setup the properties of a Particle Type to demonstrate how <b>GML-OOP</b> interacts with the features of GameMaker Studio 2, as well as how constructors can be operated through the <code><a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/with.htm">with</a></code> statement.
<br>
<h5><u>Native GML</u></h5>
<pre>
exampleParticleType = <a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_create.htm">part_type_create</a>();
<p></p>
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_life.htm">part_type_life</a>(exampleParticleType, 150, 2500);
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_shape.htm">part_type_shape</a>(exampleParticleType, <a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_shape.htm">pt_shape_disk</a>);
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_scale.htm">part_type_scale</a>(exampleParticleType, 0.25, 0.25);
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_size.htm">part_type_size</a>(exampleParticleType, 0.5, 0.5, 0, 0);
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_speed.htm">part_type_speed</a>(exampleParticleType, 0.25, 1, 0, 0);
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_direction.htm">part_type_direction</a>(exampleParticleType, 0, 359, 0.1, 0);
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_colour_rgb.htm">part_type_color_rgb</a>(exampleParticleType, 0, 255, 0, 255, 0, 255);
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_alpha3.htm">part_type_alpha3</a>(exampleParticleType, 1, 0.4, 0);
</pre>
<h5><u>GML-OOP</u></h5>
<pre>
exampleParticleType = <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType">ParticleType</a>();
<p>
<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/with.htm"><b>with</b></a> (exampleParticleType)
{
    <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType.setLife()">setLife</a>(<b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Range">Range</a>(150, 2500));
    <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType.setShape()">setShape</a>(<a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/part_type_shape.htm">pt_shape_disk</a>);
    <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType.setScale()">setScale</a>(<b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Scale">Scale</a>(0.25, 0.25));
    <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType.setSize()">setSize</a>(0.5);
    <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType.setSpeed()">setSpeed</a>(<b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Range">Range</a>(0.25, 1));
    <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType.setDirection()">setDirection</a>(<b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Range">Range</a>(0, 359), 0.1);
    <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType.setColorRGB()">setColorRGB</a>(<b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Range">Range</a>(55, 255), <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Range">Range</a>(55, 255), <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Range">Range</a>(55, 255));
    <a href="https://github.com/Mtax-Development/GML-OOP/wiki/ParticleType.setAlpha()">setAlpha</a>(1, 0.4, 0);
}
</p></pre>

Since <b>GML-OOP</b> operates on constructors, their methods can be called through the use of <code><a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/with.htm"><b>with</b></a></code> statement, which can reduce the number of times a variable referring to them has to be mentioned. These methods treat arguments that are not absolutely necessary to execute a function as optional and can be skipped by not specifying them or using <code>{undefined}</code>. In that case, default values will be supplied to skip the use of the feature that the argument is responsible for. Some features in the above code, such as the ones responsible for <code>increase</code> and <code>wiggle</code> parts of the particle properties are not used, therefore the value of <code>0</code> has to be used in the native code for them and they can be omitted in <b>GML-OOP</b>.
<br>
<br>
All of the properties set using the above methods will be saved as properties of the constructor as they have been declared. Therefore, the declared properties, such as the speed of the particle can be read through <code>exampleParticleType.speed</code>, which will refer to the declared <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Range"><b>Range</b></a></code>. Across different constructors, some of the properties saved in such a way are used for further reference by the code of the constructor itself, whereas other are saved only for the manual reference by the user. The documentation page of each constructor lists which variable can be freely modified without disrupting the code of the constructor.

<hr>
<h3>Stringifying constructors</h3>
This example will illustrate the general way <b>GML-OOP</b> constructor are stringified, as each of them has a <code>toString()</code> method, which can be called manually and will automatically alter the result of using the variable referring to the constructor as an argument of the <code><a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Strings/string.htm">string</a>()</code> function. This method will return the name of the constructor and the most relevant information in curly brackets or a pair of angle brackets if the constructor is not functional.
<br>

<h5><u>Setup</u></h5>
<pre>
exampleVector2 = <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a>(5, 50);
exampleSprite = <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Sprite">Sprite</a>(TestSprite);
exampleList = <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/List">List</a>();
exampleStack = <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Stack">Stack</a>();
exampleMap = <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Map">Map</a>();
exampleList.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/List.add()">add</a>(5, "GML-OOP", exampleSprite);
exampleStack.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Stack.add()">add</a>("GML-OOP", [5, 25, 125, 625, 3125], exampleVector2);
exampleMap.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Map.destroy()">destroy</a>();
<p></p>
<b>var</b> result_Vector2 = <a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Reference/Strings/string.htm">string</a>(exampleVector2);
<b>var</b> result_List = exampleList.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/List.toString()">toString</a>();
<b>var</b> result_Stack = exampleStack.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Stack.toString()">toString</a>(true, all, all);
<b>var</b> result_Map = exampleMap.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Map.toString()">toString</a>();
</pre>
<h5><u>Result: Vector2</u></h5>
<pre>
Vector2(x: 5, y: 50)
</pre>
<h5><u>Result: List</u></h5>
<pre>
List(3 - 5, GML-OOP, Sprite("TestSp...)
</pre>
<h5><u>Result: Stack</u></h5>
<pre>
Vector2(x: 5, y: 50)
[ 5,25,125,625,3125 ]
GML-OOP   
</pre>
<h5><u>Result: Map</u></h5>
<pre>
Map&lt;&gt;
</pre>

The output of Data Structures is shortened, as they can have a potentially infinite number of values inside of them. The constructors that are not functional because they are invalid or have been destroyed will output the name of the constructor and then a pair of angle brackets, as exemplified above with the destroyed <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Map()">Map</a> constructor. 
<br>
<br>
The constructors are automatically stringified while shown in the <a href="https://docs2.yoyogames.com/source/_build/2_interface/2_extras/debugging.html">Debugger</a>. Calling the <code>toString()</code> method in code allows for configuring the resulting string through the arguments. This has been done in the above example with the <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Stack">Stack</a> constructor to make the output multiline, as well as to change the number of elements shown and their length, in which case using the <code>all</code> constant removed these limits.

<hr>
<h3>Method chaining</h3>
Each <b>GML-OOP</b> constructor method that is not documented to return anything will return <code>{self}</code>, which is the reference to the constructor of which the method was called. Calling a method directly off that result allows for multiple calls of methods of the same constructor by mentioning the starting constructor only one time. This is comparable to the use of the <code><a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/with.htm">with</a></code> statement, however it does not change the scope in which the code is currently executed.  If a method returns a value, it cannot be chained from, unless that value is another struct containing a callable method.

<h5><u>Setup</u></h5>
<pre>
exampleVector2 = <b>new</b> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a>(5, -15);
</pre>

<h5><u>Inline</u></h5>
<pre>
<b>var</b> result = exampleVector2.<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2.add()">add</a>(5).<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2.multiply()">multiply</a>(-1).<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2.sum()">sum</a>(exampleVector2).x;
</pre>

<h5><u>Multiline</u></h5>
<pre>
<b>var</b> result = exampleVector2
	      .<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2.add()">add</a>(5)
	      .<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2.multiply()">multiply</a>(-1)
	      .<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2.sum()">sum</a>(exampleVector2)
	      .x;
</pre>

The methods in a chain are executed in order from closest to the reference to the constructor. Its values are updated instantly with each call, allowing for seamless operations, including the constructor using itself as an argument. The chain can be continued on a new constructor that was returned as a part of it. It can also end on a value that does not allow further chaining, which can then be read as the result.

Changes in whitespace are allowed in such chains if they are not breaking the names of their elements. The use of semi-colon is allowed only after the final element.

This page presents a general overview of how <b>GML-OOP</b> operates.
<hr>

<h3>Construction</h3>
Each constructor has multiple construction types, which allow them to be constructed based on different information they are provided. The most generic one is tagged to be suggested by the GameMaker code editor tooltip and is usually referred to as the "New constructor", in which case its arguments are not listed alongside other construction types above the code of the constructor, as it is done by the tags. Every constructor also has a "Constructor copy" construction type, which will cause them to duplicate the properties of the constructor of the same type as itself, when they are provided as the first argument.
<br>
<br>
All construction arguments are always saved in the <code>argument_original</code> array, which is not used by the <b>GML-OOP</b> code and is created for the reference by the developer. The arguments are then parsed in the <code>construct()</code> method, which is the only method that is generally not intended to be manually run. The <code>isFunctional()</code> method can be called at any point after construction in each constructor to confirm that the constructor has been constructed properly and is keeping its ability to function.
<br>
<br>
Since the <code>construct()</code> method and <code>argument_original</code> variable are relevant only for the construction and their purpose is the same for all constructors, they are not listed in the documentation of each constructor.

<hr>
<h3>Properties and methods</h3>
In the context of this project, the word "property" refers to a non-method variable that the constructor creates in itself, which then can be read. Some can be freely modified, others are crucial for the functionality of the constructor. The type and modifiability of each is noted on the documentation page of each constructor. The word "method" refers to a static variable that holds a function declared originally by the construction upon its construction.
<br>
<br>
After creating a constructor with the <code><b><a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/new.htm">new</a></b></code> operator or returned from a function, its properties and methods can be used while the construction is functional. All properties are declared as variables in the <code>construct()</code> method and all usable methods are declared below it. Methods have to be called using their name ended with a pair of curly baskets. Using their name without them will cause GameMaker to read the variable that stores the function, rather than actually call that function.
<br>
<br>
If the construction failed, all of its properties will be declared as <code>{undefined}</code>, which might be stringified if the functional property was meant to be a string. The methods will be declared regardless, but will not fully execute if called while the constructor is not functional. Most methods first check if their constructor is usable and will create an <b><a href="ErrorReport">ErrorReport</a></b> if the execution was not possible, with the intention of notifying the developer about the nature of the error. This by itself will not cause a crash of the application if not specifically configured to do so, but will alter the result of the <code><b><a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/return.htm">return</a></b></code> statement to the one documented as returned "On error".

<hr>
<h3>Arguments</h3>
Every argument used in construction or to call a method is documented, either directly in code above the constructor and method or in this documentation in a more detailed way. Their supported data types are documented first, followed by their name. One argument can support more than one data type, each separated by the <code>|</code> symbol in the documentation. In that case, only one data type can be provided as that argument for one specific call. The execution of the code will be adjusted according to each supported type of the argument.
<br>
<br>
Most of arguments are optional, aside from the ones that are vital for the execution of the code. Optional arguments are noted with the <code>?</code> symbol after their name and can be skipped by either not providing them or by specifying them as <code>{undefined}</code>. In that case, the code will be executed in a way that either does not use the information otherwise provided by that argument or by replacing it with a default value that is the most similar to skipping the feature the respective argument interacts with.
<br>
<br>
<b>GML-OOP</b> constructors can often be specified as an argument, which is done through variable referring to them or by constructing them directly while listing an argument.
<br>
<br>
Some arguments can be repeated if noted with <code>...</code> symbols after their name. If several arguments are listed in such a way, all of them can be repeated. It is done by specifying all repeatable arguments in the exact order as they are listed in, each time they are repeated.

<hr>
<h3>Element constructors</h3>
Several constructors have their code declared inside of the code of other constructors, making them subsidiary to them. Such constructors are referred to as the element constructors. They are not accessible globally and can be constructed only within the scope of the constructor in which their code was declared in, so by using its method or through the <code><a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/with.htm"><b>with</b></a></code> statement. The <code><a href="https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/Variable_Functions/instanceof.htm">instanceof()</a></code> function will not return their exact name, but append additional information while used with them, which can be removed using functions such as <code><a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/string_copy.htm">string_copy()</a></code>. Aside from that, element constructors are not functionally different from other constructors, including the fact that they also can have their own element constructors. 

<hr>
<h3>Constructor prototypes</h3>
Every constructor contains a <a href="https://manual-en.yoyogames.com/GameMaker_Language/GML_Overview/Functions/Static_Variables.htm"><b>static</b></a> <code>prototype</code> struct property, which allows for overwriting and extending their properties and methods. This struct is empty by default and can be manually filled with values. After that, its contents will be iterated before each construction of a constructor with the same name to add these values to it under the same property or method names.
<br>
<br>
Changes to <code>prototype</code> do not modify other contents of already existing constructors. Added contents can be removed by using <code><a href="https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Variable_Functions/variable_struct_remove.htm">variable_struct_remove()</a></code>. Each constructor has an "Empty" construction type for purposes of configuration.
<br>
<br>
Please remember that values added to a constructor in this way cannot be <a href="https://manual-en.yoyogames.com/GameMaker_Language/GML_Overview/Functions/Static_Variables.htm"><b>static</b></a> themselves and will occupy additional memory per affected constructor. This difference is negligible on its own, but requires cautious use to not become a memory problem due to overly high number of added properties or constructors with them.

<hr>
<h3>Event system</h3>
Serveral constructors contain an <code>event</code> struct property. Its properties are named after execution timings, automatically executed through a <code><a href="Callback">Callback</a></code> constructor assigned to each of them. That constructor has three properties: a method to execute, its argument and an execution scope. Using it, custom methods and their arguments can be assigned through the <code><a href="Callback">Callback</a>.<a href="Callback.set()">set()</a></code> method for execution at those timings, for example before or after rendering.
<br><br>
Either a single method can be set to a <code><a href="Callback">Callback</a></code> constructor or multiple of them can be provided in an array, causing multiple methods to be executed in order. In that case, arguments will be provided to them either as a single value that was set or if was an array, each of its values will be provided to execution of each method at a respective array position. Its values can also be nested arrays to provide multiple values as different arguments.
<br><br>
By default, the scope of execution is set to be the initial constructor, allowing direct access to its properties and methods from inside of executed methods. The event system initially does not refer to any method, so none will be executed by it. An exception to that is the <code>getPrimitiveRenderData</code> event, executed when a <code>getPrimitiveRenderData()</code> method returns data, meaning the method of this event must always return data. Setting a different method to this event allows modifying returned data before it is operated by other functionality of the constructor.

<hr>
<h3>Data type listing</h3>
Each property, argument or a returned value can accept one or multiple data types. They are either of a data type used normally in GameMaker Language or a <b>GML-OOP</b> constructor. Recognized data types will be listed in curly brackets, separated by a vertical bar if multiple data types are relevant to the context. If a <b>GML-OOP</b> constructor can be specified as an argument, its exact name will be listed, including capital letters. All other data types are listed fully in lowercase. Type listings can also narrow the data type to more specific values, formats or groups when written after the <code>:</code> symbol.
<br>
<br>
If an array is an applicable type, it will be listed with square brackets after its recognized data type and it can only contain values of that data type. Arrays are listed separately if a non-array value of the same type is also applicable. However, arrays can be listed without type as <code>[]</code>, in which case values contained in it can be of every type listed prior. Arrays listed with <code>[+]</code> will contain values of that listed type, but each of them can also be a nested array containing values of the same type.
<br>
<br>
Since <code>{undefined}</code> is used to skip all optional arguments, it is not listed as an acceptable data type for such arguments, but will still work. Methods that are not documented to return anything will return <code>{self}</code> for the purposes of <a href="Examples#method-chaining">method chaining</a>.
<br>
<br>
Examples of data type listing are the following: <code>{int}</code>, <code>{real|<b><a href="Range">Range</a></b>}</code>, <code>{real|real[]}</code>, <code>{real[+]}</code>, <code>{int:color}</code>, <code>{string:path}</code>, <code>{int:instance|struct|string|[]}</code>, <code>{undefined}</code>.
<br>
<br>
Listed below are the descriptions of data type keywords that refer to concepts found natively in GameMaker Language.
<br>
<br>
<table>
  <tr>
    <td><b>Keyword</b></td>
    <td><b>Description</b></td>
  </tr>
  <tr>
    <td>{void}</td> <td>Refers to the act of not providing any value as an argument. Used in branching the code according to <code><a href="https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/argument_count.htm">argument_count</a></code> with arguments that were not named in function declaration.</td>
  </tr>
  <tr>
    <td>{any}</td> <td>Any other non-void data type can be in its place. If noted along other data types, they will be handled differently. If noted as <code>{any:string}</code>, the value will be stringified when used.</td>
  </tr>
  <tr>
    <td>{undefined}</td> <td>A value literally declared as <code>undefined</code>, a unique data type in GameMaker Language that is not shared with any other data types. It always stringifies as it is written. A function or method that would not return any value by default returns <code>undefined</code> on attempt to read its result, but methods of <b>GML-OOP</b> constructors will return <code>{self}</code> in such case to support <a href="Examples#method-chaining">method chaining</a>.</td>
  </tr>
  <tr>
    <td>{handle}</td> <td>Reference to an internal GameMaker resource. Name of that resource will always be listed after a colon.</td>
  </tr>
    <td>{bool}</td> <td>A boolean value. Can be either a <code>true</code> or <code>false</code> constant (corresponding <code>1</code> and <code>0</code> respectively), a result of a conditional statement or a value. A numerical value that is higher than <code>0.5</code> is treated as <code>true</code> and any other values are treated as <code>false</code>.</td>
  </tr>
  <tr>
    <td>{int}</td> <td>An integer number. Refers to a whole number without a fraction. Specifying a number with a fraction in its place is not erroneous in itself, but can cause unexpected behavior. Some GameMaker resources are referred through an integer ID number, instead of as a <code>{handle}</code>, in which case the name of that resource will be listed after a colon.</td>
  </tr>
  <tr>
    <td>{real}</td> <td>A number that is either an integer or has a fraction. While <code>Infinity</code> and <code>NaN</code> are technically treated as real numbers, they are never expected to work in <b>GML-OOP</b> and can cause unexpected behavior.</td>
  </tr>
  <tr>
    <td>{string}</td> <td>A line of text of any length declared in quotation marks. If noted as <code>{string:path}</code> it has to follow a file path format unique to the function it is being used with.</td>
  </tr>
  <tr>
    <td>{char}</td> <td>A string containing exactly one character.</td>
  </tr>
  <tr>
    <td>{struct}</td> <td>A struct of any type, not necessarily constructed by one of <b>GML-OOP</b> constructors.</td>
  </tr>
  <tr>
    <td>{function}</td> <td>Either a native GameMaker Language function, a method declared to a variable or a <a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Script_Functions.htm"><b>function</b></a> statement directly specified as an argument.</td>
  </tr>
  <tr>
    <td>{constant}</td>
    <td>A numeric value referred to by a constant used in GameMaker. The beginning of the name of the relevant group of constants is always written after a colon and ended with an asterisk where the name similarities end. Note that some groups of constants are named similarly and cannot be differentiated in such a way. The appropriate constants are listed on the relevant documentation pages.</td>
  <tr>
    <td>{pointer}</td> <td>A pointer to a location in the memory. While <code>pointer_null</code> and <code>pointer_invalid</code> are technically treated as pointer they are never expected to work in <b>GML-OOP</b> and can cause unexpected behavior, although they can be returned if a valid pointer could not be returned.</td>
  </tr>
  <tr>
    <td>{self}</td> <td>Used in the code of a constructor, instance or a <code><a href="https://manual-en.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/with.htm"><b>with</b></a></code> statement. Refers to what is currently executing the code and can be used either to refer to its properties and methods or to return it as a value in a result of a <code>{function}</code> call. If stringified, it can return a <code>{string}</code> result of its <code>toString()</code> method, or if it is not present, it will stringify its non-static properties as a <code>{struct}</code>. Internally treated as the value <code>-1</code>.</td>
  </tr>
  <tr>
    <td>{all}</td>
    <td>Used either while specifying instances to collectively refer to all active ones in the current room or as an argument if listed directly to alter the result, most often to scope the number of affected elements to all existing ones. Internally treated as the value <code>-3</code>.</td>
  </tr>
  <tr>
    <td>{noone}</td> <td>Returned if a constructor or an instance would be returned, but was not possible to. Internally treated as the value <code>-4</code>.</td>
  </tr>
</table>

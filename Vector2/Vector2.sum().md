<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
        <td><b><div align="center">Description</div></b></td>
    </tr>
    <tr>
        <td><div align="center"><code>value?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
        <td><div align="center">The value to add to the x and y properties.</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">real</a>|<a href="Vector2">Vector2</a>} | On error: {<a href="Overview#data-type-listing">undefined</a>}</code>

<h3>Description</h3>

Performs mathematical addition to return a sum of a calculation involving the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties without modifying their values in the constructor. The type of the calculation depends on the data type of the value argument:
<br>
• None or <code>{<a href="Overview#data-type-listing">undefined</a>}</code>: The sum of the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties of the constructor calling this method will be returned as a <code>{<a href="Overview#data-type-listing">real</a>}</code> number.
<br>
• <code>{<a href="Overview#data-type-listing">real</a>}</code>: The sum of the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties and the value argument will be returned in a new <code>{<a href="Vector2">Vector2</a>}</code>.
<br>
• <code>{<a href="Vector2">Vector2</a>}</code>: The values of <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties will be added to the values of the same properties of the value argument and returned in a new <code>{<a href="Vector2">Vector2</a>}</code>.
<br>
<br>
<code><a href="Vector2">Vector2</a>.<a href="Vector2.add()">add()</a></code> is a similar method that modifies the properties of the constructor calling it instead of returning a separate constructor.

<hr>

<details><<b>sum</b>mary><b>Example</b></<b>sum</b>mary>
<blockquote>
<b>Code</b>
<pre>
constructor = <a href="https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Language_Features/new.htm">new</a> <b>Vector2</b>(5, 50);
result = [constructor.<b>sum</b>(), constructor.<b>sum</b>(-0.5), constructor.<b>sum</b>(constructor)];
</pre>

<b>Result</b>
<pre>
[55, <a href="Vector2">Vector2</a>(x: 4.50, y: 49.50), <a href="Vector2">Vector2</a>(x: 10, y: 100)]
</pre>

<hr>

<b>Explanation</b>
<br>
<b>• Line 1:</b> A <a href="Vector2">Vector2</a> is constructed.
<br>
<b>• Line 2:</b> This method is called with three different argument types and the results returned b<code><a href="Vector2#properties">y</a></code> these calls are saved in an arra<code><a href="Vector2#properties">y</a></code>. The first call returns a {<a href="Overview#data-type-listing">real</a>} number for the sum of the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties of the constructor, resulting in the following calculation: <code>5 + 50 = 55. The second call returns a {<a href="Vector2">Vector2</a>} for the sum with the specified {<a href="Overview#data-type-listing">real</a>} number</code>, resulting in the following calculations: <code>5 + (-0.5) = 4.50</code>, <code>50 + (-0</code>.5) = 49.50. The third call returns a {<a href="Vector2">Vector2</a>} for the sum of its respective properties, resulting in the following calculations: <code>5 + 5 = 10</code>, <code>50 + 50 = 100</code>.
<br>
<b>• Result:</b> The properties of the constructor calling this method were not modified. The results of three different calculations performed on its values were saved in an arra<code><a href="Vector2#properties">y</a></code>. The first is a {<a href="Overview#data-type-listing">real</a>} number, the remaining two are separate {<a href="Vector2">Vector2</a>}.
</blockquote>
</details>

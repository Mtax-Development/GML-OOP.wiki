<h3>Argument</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
        <td><b><div align="center">Description</div></b></td>
    </tr>
    <tr>
        <td><div align="center"><code>value</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">No</div></td>
        <td><div align="center">The value to add to the x and y properties.</div></td>
    </tr>
</table>

<h3>Returns</h3>

Not applicable.

<h3>Description</h3>

Modifies the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties of the <code><a href="Vector2">Vector2</a></code> executing this method to perform a mathematical addition of the specified value argument, depending on its data type:
<br>
• <code>{<a href="Overview#data-type-listing">real</a>}</code>: the number will be added to both <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties.
<br>
• <code>{<a href="Vector2">Vector2</a>}</code>: the values in its <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties will be added to the respective <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties of the <code><a href="Vector2">Vector2</a></code> executing this method.
<br>
<br>
<code><a href="Vector2">Vector2</a>.<a href="Vector2.sum()">sum()</a></code> is a similar method, which does not modify the properties of a constructor executing it. Instead, it constructs and returns a <code><a href="Vector2">Vector2</a></code> with properties containing the result of the calculation.

<hr>

<details><summary><b>Example</b></summary>
<blockquote>
<b>Code</b>
<pre>
constructor = [<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Language_Features/new.htm">new</a> <code><a href="Vector2">Vector2</a></code>(5, 50), <a href="https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Language_Features/new.htm">new</a> <code><a href="Vector2">Vector2</a></code>(5, 50)];
constructor[0].<b>add</b>(5);
constructor[1].<b>add</b>(<a href="https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Language_Features/new.htm">new</a> <code><a href="Vector2">Vector2</a></code>(15, -5));
</pre>

<b>Result</b>
<pre>
[<a href="Vector2">Vector2</a>(x: 10, y: 55), <code><a href="Vector2">Vector2</a></code>(x: 20, y: 45)]
</pre>

<hr>

<b>Explanation</b>
<br>
<b>• Line 1:</b> Two <code><a href="Vector2">Vector2</a></code> are constructed in an array.
<br>
<b>• Line 2:</b> This method is called using the first constructor in the array, providing one argument with the <code>{<a href="Overview#data-type-listing">real</a>}</code> data type, that being the value of <code>5</code>. It is added both to <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties, resulting in the respective calculations: <code>5 + 5 = 15</code>, <code>50 + 5 = 55</code>.
<br>
<b>• Line 3:</b> This method is called using the second constructor in the array, providing one argument with a <code><a href="Vector2">Vector2</a></code> constructed for this operation only, with the values of <code>15</code> and <code>-5</code> for its <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties respectively. The values of these properties are added to the properties of the constructor calling this method, resulting in the respective calculations: <code>5 + 15 = 20</code>, <code>50 + (-5) = 45</code>.
<br>
<b>• Result:</b> The <code><a href="Vector2">Vector2</a></code> calling this method had its <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties modified with the above calculations.
</blockquote>
</details>

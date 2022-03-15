<h3>Arguments</h3>

<table style="text-align:center;">
    <tr>
        <td><b><div align="center"><b>Name</b></div></b></td>
        <td><b><div align="center"><b>Type</b></div></b></td>
        <td><b><div align="center"><b>Optional</b></div></b></td>
        <td><b><div align="center"><b>Description</b></div></b></td>
    </tr>
    <tr>
        <td><div align="center"><code>value</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">real</a>|<a href="Vector2">Vector2</a>}</code></div></td>
        <td><div align="center">Yes</div></td>
        <td><div align="center">The value to add to the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties.</div></td>
    </tr>
</table>

<h3>Returns</h3>

• <code><a href="Overview#data-type-listing">{real}</a></code> if the <code>value</code> argument is specified as <a href="Overview#data-type-listing"><code>{undefined}</code></a> or not provided.
<br>
• <a href="Vector2"><code>{Vector2}</code></a></code> if the the <code>value</code> argument is specified as the <a href="Overview#data-type-listing"><code>{real}</code></a> or <a href="Vector2"><code>{Vector2}</code></a> data type.

<h3>Description</h3>

Performs mathematical <a href="https://en.wikipedia.org/wiki/Addition">addition</a> to return a sum of a calculation involving the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties without modifying their values in the constructor. The type of the calculation depends on the data type of the <code>value</code> argument:
<br>
• None or <a href="Overview#data-type-listing"><code>{undefined}</code></a>: The sum of the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties of the constructor calling this method will be returned as a <a href="Overview#data-type-listing"><code>{real}</code></a> number.
<br>
• <code><a href="Overview#data-type-listing">{real}</a></code>: The sum of the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties and the <code>value</code> argument will be returned in a new <a href="Vector2"><code>{Vector2}</code></a>.
<br>
• <a href="Vector2"><code>{Vector2}</code></a>: The values of <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties will be added to the values of the same properties of the <code>value</code> argument and returned in a new <a href="Vector2"><code>{Vector2}</code></a>.

<code><a href="Vector2">Vector2</a>.<a href="Vector2.add()">add()</a></code> is a similar method that modifies the properties of the constructor calling it instead of returning a separate constructor.

<hr>

<details><summary><b>Example</b></summary>
<blockquote>
<b>Code</b>
<pre>
constructor = <a href="https://manual.yoyogames.com/#t=GameMaker_Language/GML_Overview/Language_Features/new.htm"><b>new</b></a> <a href="Vector2">Vector2</a>(5, 50);
result = [constructor.<b>sum</b>(), constructor.<b>sum</b>(-0.5), constructor.<b>sum</b>(constructor)];
</pre>
<b>Result</b>
<pre>
[55, <a href="Vector2">Vector2</a>(<a href="Vector2#properties">x</a>: 4.50, <a href="Vector2#properties">y</a>: 49.50), <a href="Vector2">Vector2</a>(<a href="Vector2#properties">x</a>: 10, <a href="Vector2#properties">y</a>: 100)]
</pre>

<hr>

<b>Explanation</b>
<br>
<b>• Code line 1</b>: A <a href="Vector2"><code>Vector2</code></a> is constructed.
<br>
<b>• Code line 2</b>: This method is called with three different argument types and the results returned by these calls are saved in an array. The first call returns a <a href="Overview#data-type-listing"><code>{real}</code></a> number for the sum of the <code><a href="Vector2#properties">x</a></code> and <code><a href="Vector2#properties">y</a></code> properties of the constructor, resulting in the following calculation: <code>5 + 50 = 55</code>. The second call returns a <a href="Vector2"><code>{Vector2}</code></a> for the sum with the specified <a href="Overview#data-type-listing"><code>{real}</code></a> number, resulting in the following calculations: <code>5 + (-0.5) = 4.50</code>, <code>50 + (-0.5) = 49.50</code>. The third call returns a <a href="Vector2"><code>{Vector2}</code></a> for the sum of its respective properties, resulting in the following calculations: <code>5 + 5 = 10</code>, <code>50 + 50 = 100</code>.
<br>
<b>• Result</b>: The properties of the constructor calling this method were not modified. The results of three different calculations performed on its values were saved in an array. The first is a <a href="Overview#data-type-listing"><code>{real}</code></a> number, the remaining two are separate <a href="Vector2"><code>{Vector2}</code></a>.
</blockquote>
</details>
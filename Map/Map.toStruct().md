<h3>Arguments</h3>

None.

<h3>Returns</h3>
<code>{<a href="Overview#data-type-listing">struct</a>}</code>

<h3>Description</h3>

Create a struct with all keys and values of this <code><a href="Map">Map</a></code>, as well as its nested <code><a href="Map">Map</a></code>s represented as structs. Keys with names that do not follow variable naming rules will not be accessible with the struct variable dot notation, but can still be accessed through a function or an accessor.

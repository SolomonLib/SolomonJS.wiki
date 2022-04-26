<h1>Generics reference</h1>

<h4>What's a generic?</h4>
A Solomon generic is anything added by SolomonJS that does not use the standard $xx format. These are primarily used for internal functionality but can be freely used outside of Solomon for any javascript need.

<h4>List of generics</h4>
<ul>
<li> <code>gen(input)</code> - Creates a new dom node then returns it. </li>
<li> <code>pullID(id)</code> - Grabs a node based on the provided id. </li>
<li> <code>pullCN(class)</code> - Grabs nodes based on the provided class. </li>
<li> <code>body</code> - A generic variable that grabs the body of the document. </li>
<li> <code>val(id, input_value)</code> - Returns the value of [id] if no input_value is provided, changes the value of element [id] to input_value otherwise. </li>

</ul>
If something isn't working feel free to open an issue, but don't create an duplicate issue.

### Load Blackprint required files
There are styles, template, and scripts that need to be loaded.<br>
Blackprint only giving support on modern browser, because it's designed for the future.

```html
<!-- Must be loaded first -->
<script src="https://cdn.jsdelivr.net/npm/blackprint-interpreter@latest/dist/interpreter.js"></script>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/blackprint-sketch@latest/dist/blackprint.min.css">
<script src="https://cdn.jsdelivr.net/npm/scarletsframe@0.31.0/dist/scarletsframe.es6.js"></script>
<script src="https://cdn.jsdelivr.net/npm/blackprint-sketch@latest/dist/blackprint.html.js"></script>
<script src="https://cdn.jsdelivr.net/npm/blackprint-sketch@latest/dist/blackprint.min.js"></script>
```

```js
// Create Blackprint, `sketch` in this documentation will refer to this
var sketch = new Blackprint.Sketch();

// Get the container and attach it into the DOM (If you're not using sf-views for routing)
document.body.appendChild(sketch.cloneContainer());
```

## Import Blackprint nodes
If you have exported Blackprint into JSON, then you can easily import it like below:
```js
// After imported it will automatically appended into the DOM container
var nodes = sketch.importJSON('{...}');
// nodes = [iface, iface, ...]
```

### Create single Blackprint node
To create new node and put it on the DOM you can call<br>
`sketch.createNode(namespace, options)`<br>

Namespace is the registered node handler from `sketch.registerNode`.<br>
Options is a value for the registered node element from `sketch.registerInterface`.<br>

```js
// Create the node to the view
var iface = sketch.createNode('math/multiply', {x:20, y:20});
// iface = ScarletsFrame component
// iface.node == the node handler
```

### Get created node list
Blackprint does expose model and components through `sketch.scope('modelName')`.
```js
var nodeList = sketch.scope('nodes').list;
var connectionList = sketch.scope('cables').list;
```

### Blackprint options
Currently the available options still limited

|name|value|
|---|---|
|visualizeFlow|`true/false`|

```js
sketch.settings(name, value);
```

### Export Blackprint nodes
The nodes can be exported as JSON, but it's like the node namespace, position, value, and the connections.
```js
var str = sketch.exportJSON();
// {"math/multiply":[...], ...}
```

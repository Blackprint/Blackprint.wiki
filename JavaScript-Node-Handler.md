This documentation is for [interpreter-js](https://github.com/Blackprint).
> Warning: The interpreter haven't reach it stable version (semantic versioning at v1.0.0)<br>
> The available API is almost similar with Blackprint.Sketch
> The documentation here only write the different API

### Register new node interface type
An interface is designed for communicate the node handler with the JavaScript's runtime API. Because there're no HTML to be controlled, this would be little different with the browser version.

```js
// -> (node identifier, callback)
Blackprint.Interpreter.registerInterface('logger', function(iface, bind){
	// `bind` is used for bind `iface` property with a function
	// And polyfill for ScarletsFrame element binding system

	var myLog = '...';
	bind({
		get log(){
			return myLog;
		},
		set log(val){
			myLog = val;
			console.log(val);
		}
	});

	// After that, you can get/set from `iface` like a normal property
	// iface.log === '...';

	// In the iface object, it simillar with: https://github.com/Blackprint/Blackprint
	iface.clickMe = function(){...}
});
```

## Node handler registration
This is where we register our logic with Blackprint.<br>
If you already have the browser version, you can just copy it without changes.<br>
It should be compatible if it's not accessing any Browser API.<br>

```js
// -> (namespace, callback)
Blackprint.Interpreter.registerNode('myspace/button', function(node, iface){
    // Use iface handler from instance.registerInterface('button')
    iface.type = 'button';
    iface.title = "My simple button";

    // Called after `.button` have been clicked
    node.onclicked = function(ev){
        console.log("Henlo", ev);
    }
});
```

## Node handler registration
```js
// Create Blackprint Interpreter instance, `instance` in this documentation will refer to this
var instance = new Blackprint.Interpreter();

// Example: Create new node (after registration)
var node = instance.createNode('math/multiply', {/* node options */});

// Clear all nodes on this instance
instance.clearNodes();

// Example: Import nodes from JSON (after registration)
instance.importJSON(/* JSON || Object */);
```
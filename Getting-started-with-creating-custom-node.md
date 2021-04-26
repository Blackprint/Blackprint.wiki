Before we get started, it would be better if you understand how we will implement the nodes.<br>
There are 2 type of registration:

|Register|Information|Role|
|---|---|---|
|**Node**|Data and type assignment|will be used like an object to store and obtaining data from IFace|
|**Interface/IFace**|System/Browser interface|will be used for User Interface on the browser or interface for interacting with System/Library/Browser API.|

---

Below is the flow visualization and description:<br>
![chrome_gm7MrovI2A](https://user-images.githubusercontent.com/11073373/116014638-6e263100-a660-11eb-975e-21bb6c350edf.png)

Blackprint Interpreter will load JSON and create every Node from it by using the [registered node](https://github.com/Blackprint/Blackprint/wiki/Node-Handler-(Node)) in the interpreter. The created Node will just act like an object for storing data, validating, or do some data processing. The Node will search for it's interface assigned in `iface.interface` that was [registered](https://github.com/Blackprint/Blackprint/wiki/Node-Interface-(IFace)) on the interpreter, if it was undefined the default node interface will be used. The IFace will bind itself with the Node, and both of them can interact from the object reference. Blackprint Interpreter will handle the data flow for every Node, and the custom IFace will handle the data events from both System or Node's data changes.

Maybe it's better to try with some example or experimenting if you still confused.

---

Alright, let's clone these repository.
```sh
$ git clone --depth 1 https://github.com/Blackprint/Blackprint.git .
$ git clone --depth 1 https://github.com/Blackprint/blackprint.github.io.git ./example
$ git clone --depth 1 https://github.com/Blackprint/interpreter-js.git ./interpreter-js
$ git clone --depth 1 https://github.com/Blackprint/nodes.git ./nodes

# Create symbolic link to Blackprint's dist folder
# (Windows: may need administrator privileges)
$ mklink /D ".\example\dist" "..\dist"

# For linux
$ ln -s dist ./example

# Install the dependency from ./Blackprint/package.json
$ npm i
```

## Starting the server and the compiler
```sh
$ npm start

# The compiled interpreter-js and nodes will be placed on ./dist folder
# You will also need to add your new custom node's .js, .css on /example/public/index.html
```

## Modifying the code
You can modify `/gulpfile.js` for customize the compiler.
Currently I'm figuring a better way to make the development more easier, so this may be changed.

The `/example/public` folder have default `index.html` for getting started, and your `css` and `js` should be written into `/example/src` or `/src` folder and your browser should being refreshed automatically.

The compiler already have file timestamp versioning to avoid browser cache, so you don't need to press CTRL+F5 every time you modify your code in `/src`.

## Compiling the code
The compilation process will minify your code and also run Babel transpiler to support low end browser.
```sh
$ npx gulp compile
```
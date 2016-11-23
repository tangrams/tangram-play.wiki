This is a page documenting Tangram's usage in more advanced JavaScript development environments. Read this if you are a developer used to bundling your libraries and modules with `require()`, or with ES6's `import` statement. (Neither of these are native functionality for current browsers, and require a combination of [Babel](https://babeljs.io/) + [Browserify](http://browserify.org/)/[Webpack](https://webpack.github.io/), or similar.)

The short story is that **Tangram is not a bundle-able module** because of the way it sends a copy of its own code to [web workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers). Tangram must be reachable at a URL to do this, but inside of a JavaScript bundle (such as one produced via Browserify or Webpack) Tangram cannot access that copy of itself. You **must** include Tangram as a separate `<script>` tag inside of your HTML:

```html
<script src="https://mapzen.com/tangram/tangram.min.js"></script>
```

As far as we know, there is no workaround for this.

The best place to put it is before loading or running any bundled script that calls for Tangram. The result is that the `Tangram` object will already be in the browser's global scope by the time your bundled application script is run:

```js
/* global Tangram */
var layer = Tangram.leafletLayer({ scene: url });
```

**Remember this: Tangram is only available globally.**

## You should continue to import Leaflet

Leaflet is a bundleable module. It adheres to the [Universal Module Definition (UMD)](https://github.com/umdjs/umd), a superset of module bundling patterns that includes [Asynchronous Module Definition (AMD)](https://github.com/amdjs/amdjs-api/wiki/AMD) (used by [RequireJS](http://requirejs.org/docs/whyamd.html)) and [CommonJS](http://www.commonjs.org/) (used by Node.js, Browserify, and Webpack). This distinction is not important right now, but some of these names will come up later.

We recommend that you continue to import Leaflet as a module if this is the development pattern you already use:

```js
var L = require('leaflet');
```

You do not need to manage the load order of Leaflet and Tangram libraries, you only need to make sure both have loaded by the time your application script [initializes Tangram](https://mapzen.com/documentation/tangram/Javascript-API/#scene).

Under the hood, when Leaflet is imported, it automatically exposes the `L` object globally as well. Tangram, which exists globally, therefore looks for `window.L`. It is not actually aware of `L` in the local (module) scope.

## Shimming Tangram for Browserify

A common practice is to "shim" non-CommonJS-compatible modules so that all dependencies are declared in the same way. Doing so can make your code easier to understand, since you make it clear what libraries your module depends on. This also provides one future-proof advantage: should the shimmed modules ever become compatible for bundling, one only needs to remove the shim.

Shimming Tangram is not technically required. Recall that Tangram is already global; you do not need to `require()` it inside a module if you do not wish to.

```js
var L = require('leaflet');
var Tangram = require('tangram'); // This won't load.
```

Since Tangram is not bundleable, `require()`ing Tangram is this way will fail. You will need [browserify-shim](https://github.com/thlorenz/browserify-shim), which will "shim" the `require()` statement such that the local reference will correctly point to the global reference for Tangram. (See [documentation](https://github.com/thlorenz/browserify-shim/tree/master/examples/dependency-with-global).)

In short, you will need to include this entry in your application's `package.json` file:

```json
"browserify-shim": {
  "tangram": "global:Tangram"
}
```

Next, you will need to include `browserify-shim` in Browserify's transform options. This is usually also done inside `package.json` ([documentation](https://github.com/thlorenz/browserify-shim#2-register-browserify-shim-as-a-transform-with-browserify)), but can vary based on what flavor of build process you prefer, so I will not go into further details here.

## Shimming Tangram for Webpack

If your bundling environment is based on Webpack, you will also need to specify a shim for Webpack.

## Using ES6 / ES2015

If you transpile ES6 (aka ES2015) using something like Babel, the `import` statement is fundamentally similar to the `require()` statement.

```js
import L from 'leaflet';
import Tangram from 'tangram'; 
```

Again, remember to shim Tangram in your build process for the import to succeed. (And, again, this is not required.)

This is a page documenting Tangram's usage in more advanced JavaScript development environments. Read this if you are a developer used to bundling your libraries and modules with `require()`, or with ES6's `import` statement. (Neither of these are native functionality for current browsers, and require a combination of [Babel](https://babeljs.io/) + [Browserify](http://browserify.org/)/[Webpack](https://webpack.github.io/), or similar.)

The short story is that **Tangram is not a bundle-able module** because of the way it sends a copy of its own code to [web workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers). Tangram must be reachable at a URL to do this, but inside of a JavaScript bundle (such as one produced via Browserify or Webpack) Tangram cannot access that copy of itself. You **must** include Tangram as a separate `<script>` tag inside of your HTML:

```html
<script src="https://mapzen.com/tangram/tangram.min.js"></script>
```

As far as we know, there is no workaround for this. We want to make Tangram bundle-able in the future and you can follow along with progress [in this issue](https://github.com/tangrams/tangram/issues/252).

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

However! If you try to, there is a gotcha.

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

If your bundling environment is based on Webpack, you will also need to specify a shim if you choose to import Tangram. (TODO: how to do this?)

## Using ES6 / ES2015

If you write ES6 (aka ES2015), the `import` statement is fundamentally similar to the `require()` statement.

```js
import L from 'leaflet';
import Tangram from 'tangram'; // Optional
```

If you import Tangram, remember to shim it in your build process.

## Using React

You can wrap a `<div>` element for Leaflet inside of a React component if you wish. In the spirit of Tangram's [`simple-demo`](https://github.com/tangrams/simple-demo) repository, here is the simplest React component you can write to initialize a Leaflet map with Tangram (using ES2015):

```js
import React from 'react';
import L from 'leaflet';
import Tangram from 'tangram';

class LeafletMap extends React.Component {
  componentDidMount () {
    const map = L.map(this.mapEl);
    const layer = Tangram.leafletLayer({
       scene: 'https://mapzen.com/carto/bubble-wrap-style/bubble-wrap.yaml',
       attribution: '<a href="https://mapzen.com/tangram">Tangram</a> | &copy; OSM contributors | <a href="https://mapzen.com/">Mapzen</a>'
    });
    layer.addTo(map);

    map.setView([40.70531887544228, -74.00976419448853], 15);
  }

  render () {
    return (
      <div ref={(ref) => {this.mapEl = ref }} />
    );
  }
}

export default LeafletMap;
```

This component can be incorporated into your React application normally. (Make sure you've also added Leaflet's stylesheet and styles for giving your map a size and position somewhere in your application.)

The problem about this is that it's merely a wrapper around Leaflet and it may not seem very React-like. And it's not. Leaflet will continue to manage its own DOM and state, so if other parts of your application need Leaflet to respond to a state change, you will need to add additional code to handle this. Similarly, interacting with Leaflet UI will not report state changes in your map back to your application unless you add your own handlers for this as well. You can check out [`react-leaflet`](https://github.com/PaulLeCam/react-leaflet) for one solution to this problem.

### react-leaflet

At the time of this writing this is still a very new library. It has recently been upgraded to work with Leaflet v1.

Here's the simplest way to add Tangram to a map initialized with react-leaflet:

```js
import React from 'react';
import { Map } from 'react-leaflet';
import Tangram from 'tangram';

class LeafletMap extends React.Component {
  componentDidMount () {
    const layer = Tangram.leafletLayer({
       scene: 'https://mapzen.com/carto/bubble-wrap-style/bubble-wrap.yaml',
       attribution: '<a href="https://mapzen.com/tangram">Tangram</a> | &copy; OSM contributors | <a href="https://mapzen.com/">Mapzen</a>'
    });

    layer.addTo(this.map.leafletElement);
  }

  render () {
    return (
      <Map center={[40.70532, -74.00976]} zoom={15} ref={(ref) => { this.map = ref }} />
    );
  }
}

export default LeafletMap;
```

Things to test:

1. Because map state like position and zoom are props, you should be able to control the map view using a React data flow. How does re-rendering happen? Does it rebuild Leaflet or does it call the appropriate Leaflet methods for adjusting state?
2. Props on `<Map>` do not update dynamically when you interact with the map directly (like panning or zooming). So is the best way to read from map state using the reference to the Leaflet instance?
Suppose you have an ES6 module like this:

```js
import foo from 'foo';
var bar = foo.toUpperCase();
export default bar;
```

You can convert it to one of three formats:

* **AMD** (asynchronous module definition) - works with e.g. [RequireJS](http://requirejs.org/)
* **CommonJS** - works in node.js or with [Browserify](http://browserify.org/)
* **UMD** (universal module definition) - works as an AMD module, a CommonJS module, or as a browser global

For the rest of this page, `source` refers to the contents of the module above. [You can try converting modules in your browser here](http://www.rich-harris.co.uk/esperanto/).

## Understanding named/default imports/exports

Read the page on [[strict mode]] to understand the nuances around named versus default imports and exports. The standard behaviour is to only allow *default* imports and exports with one-to-one transformations - if you want to use named imports/exports, you must pass the `strict: true` option, but make sure you understand the trade-offs!

## AMD

To create an AMD module:

```js
var amd = esperanto.toAmd( source );

// amd.code
define(['foo'], function (foo) {

  'use strict';
	
  var bar = foo.toUpperCase();
  return bar;

});
```

With [[strict mode]]:

```js
var amd = esperanto.toAmd( source, { strict: true });

// amd.code
define(['exports', 'foo'], function (exports, foo) {

  'use strict';

  var bar = foo.default.toUpperCase();
  exports.default = bar;

});
```

## CommonJS

To create a CommonJS module:

```js
var cjs = esperanto.toCjs( source );

// cjs.code
(function () {

  'use strict';
	
  var foo = require('foo');
  var bar = foo.toUpperCase();
  module.exports = bar;

}).call(global);
```

With [[strict mode]]:

```js
var cjs = esperanto.toCjs( source, { strict: true });

// cjs.code
(function () {

  'use strict';

  var foo = require('foo');
  var bar = foo.default.toUpperCase();
  exports.default = bar;

}).call(global);
```

## UMD

To create a UMD module (note that you must supply a name for the export):

```js
var umd = esperanto.toUmd( source, { name: 'myModule' });

// umd.code
(function (global, factory) {

  'use strict';

  if (typeof define === 'function' && define.amd) {
    // export as AMD
    define(['foo'], factory);
  } else if (typeof module !== 'undefined' && module.exports && typeof require === 'function') {
    // node/browserify
    module.exports = factory(require('foo'));
  } else {
    // browser global
    global.myModule = factory(global.foo);
  }

}(typeof window !== 'undefined' ? window : this, function (foo) {

  'use strict';
	
  var bar = foo.toUpperCase();
  return bar;

}));
```

With [[strict mode]]:

```js
var umd = esperanto.toUmd( source, { name: 'myModule', strict: true });

// umd.code
(function (global, factory) {

  'use strict';

  if (typeof define === 'function' && define.amd) {
    // export as AMD
    define(['exports', 'foo'], factory);
  } else if (typeof module !== 'undefined' && module.exports && typeof require === 'function') {
    // node/browserify
    factory(exports, require('foo'));
  } else {
    // browser global
    global.myModule = {};
    factory(global.myModule, global.foo);
  }

}(typeof window !== 'undefined' ? window : this, function (exports, foo) {

  'use strict';

  var bar = foo.default.toUpperCase();
  exports.default = bar;

}));
```

## Options

The second argument, if supplied, is an `options` object:

* `strict` - `true` if you want to use [[strict mode]]
* `name` - what name to use for the global export if you're using `.toUmd()`
* `banner` - a string to prepend to the output
* `footer` - a string to append to the output
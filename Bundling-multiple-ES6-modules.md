If you're building a library or application using ES6 modules, the likelihood is that you'll have multiple files that depend on each other, plus various third party dependencies that *aren't* ES6 modules.

If it's a library, you'll also need to export some functions in such a way that they can be used by other developers.

Esperanto lets you bundle your ES6 modules into a single file in one of three formats:

* **AMD** (asynchronous module definition) - works with e.g. [RequireJS](http://requirejs.org/)
* **CommonJS** - works in node.js or with [Browserify](http://browserify.org/)
* **UMD** (universal module definition) - works as an AMD module, a CommonJS module, or as a browser global

It's a bit like Browserify or RequireJS, except that the end result is more compact, and you can use ES6 module features like [[cycles]] and [[bindings]]. Unlike certain other ES6 module bundlers, Esperanto has no problem with external dependencies, or with exporting functions and values from your bundle.

TODO...
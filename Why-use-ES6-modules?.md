## Why use modules at all?

The benefits of module systems are many:

* **Code organisation:** modules allow (or, perhaps, force) you to split your code up into logical chunks, rather than dumping everything in a single mammoth script file
* **Dependency resolution:** no more manual ordering of `<script>` tags! You don't need to tell the browser that it needs to load Underscore before it can load Backbone - the module loader already knows
* **Collaboration:** ever worked on a codebase with other people? Ever edited the same file as someone else, then spent longer resolving merge conflicts than you did writing the code in the first place? Modules largely solve this problem
* **Optimisation:** a module system can intelligently bundle your code up into a single file for deployment

I could go on, but the fact that you're here suggests you probably already know about modules. Just to recap, there are two main flavours of module in JavaScript-land:

* **AMD** (asynchronous module definition) - works with e.g. [RequireJS](http://requirejs.org/)
* **CommonJS** - works in node.js or with [Browserify](http://browserify.org/)

There's also **UMD** (universal module definition), which works as an AMD module, a CommonJS module, or as a browser global.

## What's so great about ES6 modules?

For one thing, it's the first time we've had modules that are actually part of the language. Now that the standard has been formalised, we can look forward to a future in which browsers (and node.js, eventually) natively support ES6 modules. So code written in ES6 modules is future-proof.

Even if that wasn't the case, there's lots to like about ES6 modules. For a comprehensive overview, I'll defer to [Axel Rauschmayer](http://rauschma.de/): [ECMAScript 6 modules: the final syntax](http://www.2ality.com/2014/09/es6-modules-final.html). Some of the features I particularly like:

* The syntax is nicer - certainly nicer than AMD, which frankly looks a bit weird (I say that as a long time RequireJS advocate). You don't have to indent everything!
* [Cyclic dependencies](Cycles) are supported - no more futzing around with secondary `require()` statements inside your AMD module, or choosing between single function exports and putting everything on the `exports` object in CommonJS
* Modules export [[bindings]] rather than values


## Why use Esperanto?

You want to write ES6 modules, but you also want...

* ...to run the code that you write!
* ...to use external libraries that aren't written in ES6
* ...to allow other developers to use your code

To do any of those things, you need to convert your ES6 modules to AMD, CommonJS or UMD. That's where Esperanto comes in. See [[Comparisons with other tools]] to learn why Esperanto is the best tool for the job.
# What is strict mode, and when should I use it?

ES6 modules support both *default* and *named* imports and exports:

```js
// default
import foo from 'foo';
var bar = foo.toUpperCase();
export default bar;

// named
import { foo, bar } from 'baz';
var bar = foo.toUpperCase();
export { qux };
```

See [jsmodules.io](http://jsmodules.io/) for an explanation of the difference.

This is a good design, but [it poses problems](https://gist.github.com/domenic/4748675) for developers who want to use ES6 modules with existing codebases. A CommonJS representation of the first example above might look like this:

```js
var foo = require('foo').default;
var bar = foo.toUpperCase();
exports.default = bar;
```

As long as `foo` is also a transpiled ES6 module with a `default` property (or a CommonJS module that had a `default` property added by design), that's fine - as far as *this* module is concerned. But if `foo` is an external library, that almost certainly won't be the case.

On the other side of the fence, if someone were to require this converted ES6 module from within another CommonJS module, they'd have the same problem in reverse - they'd have to know that they needed to append `.default` to all their `require()` statements.

The reasons for this design decision are good, but it poses a huge problem for interoperability. No matter how well designed ES6 modules are, if no-one can use modules from the npm ecosystem inside their ES6-authored apps - or if libraries written with ES6 modules can't be used by anyone else - then they'll continue to be a 'standard' in name only.

Interoperability is a top priority for Esperanto.

### The solution

Some of the brightest minds in the industry have wrestled with interoperability. [See](https://github.com/esnext/es6-module-transpiler/issues/85) [these](https://github.com/6to5/6to5/issues/95) [threads](https://gist.github.com/domenic/4748675)! There are many open issues on many different projects attempting to tackle this problem.

Most of the proposed solutions introduce a lot of complexity. But that complexity melts away if - for the purposes of interoperability - you sacrifice named imports and exports *at the boundaries of your code*.

Esperanto would transpile the module above like so:

```js
var foo = require('foo');
var bar = foo.toUpperCase();
module.exports = bar;
```

(Actually, that's not true - it adds a `use strict` pragma and wraps it in an IIFE bound to the global scope, because that's what the ES6 spec mandates. But you get the idea.)

We can now publish this ES6-authored module, and it will work seamlessly with existing code, without forcing other people to use a particular module loader, or making it necessary to gain industry-wide agreement on which clever hack we're going to use.

### But I want to use named imports and exports!

You can! Within a bundle, there are no restrictions:

```js
// exporter.js
export var count = 0;
export function increment () {
  count += 1;
}

// importer.js
import { count, incr } from './exporter';

console.log( count ); // logs 0
incr();
console.log( count ); // logs 1
```
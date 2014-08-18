# What is defaultOnly, and when should I use it?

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

This is a good design, but [it poses problems](https://gist.github.com/domenic/4748675) for developers who want to use ES6 modules with existing codebases. An AMD representation of the first example above might look like this:

```js
define(['foo','exports'], function (__import_1,exports) {
  var foo = __import_1.default;
  var bar = foo.toUpperCase();
  exports.default = bar;
});
```

As long as `foo` is also a transpiled ES6 module with a `default` property (or an AMD module that had a `default` property added by design), that's fine - as far as *this* module is concerned. But if `foo` is an external library, that almost certainly won't be the case.

On the other side of the fence, if someone were to require this ES6 module from within an AMD module, they'd have the same problem in reverse.

Esperanto's `defaultOnly` option solves this problem. As long as you're not using named imports or exports, it will cause modules to behave as you (as a seasoned user of AMD or CommonJS modules) would naturally expect:

```js
define(['foo'],function (foo) {

  'use strict';

  var bar = foo.toUpperCase();
  return bar;

});
```
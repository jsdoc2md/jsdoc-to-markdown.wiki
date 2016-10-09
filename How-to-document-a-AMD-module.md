1\. Say you have an AMD module you'd like to document.

```js
define(function () {
  function add (a, b) {
    return a + b
  }
  return add
})
```

2\. Given that jsdoc2md only generates markdown for **documented** identifiers and modules, you must document each identifier you want to appear in output - including the module. Therefore, **you must use `@module` at the top of file to document the module**.

```js
/**
 * A module for adding two values.
 * @module add-two-values
 */

define(function () {
  /**
   * Add two values.
   */
  function add (a, b) {
    return a + b
  }

  return add
})
```

3\. Still, the `add` function above will not appear in output as jsdoc3 neither documents IIFE internals nor understands it's the exported value. So, we explicitly declare it as the exported value by marking it as an `@alias` of the module:

```js
/**
 * A module for adding two values.
 * @module add-two-values
 */

define(function () {
  /**
   * Add two values.
   * @alias module:add-two-values
   */
  function add (a, b) {
    return a + b
  }

  return add
})
```

4\. This file will now appear in jsdoc2md output. Without the `@module` tag it will not appear.

## Tips

1\. If you're not sure what the [**namepath**](http://usejsdoc.org/about-namepaths.html) for a given identifier is, run `jsdoc2md --namepaths` against your code for a full list:

```
$ jsdoc2md example.js --namepaths
{
  "module": [
    "module:add-two-values"
  ],
  "class": [],
  "constructor": [],
  "mixin": [],
  "member": [],
  "namespace": [],
  "constant": [],
  "function": [
    "module:add-two-values"
  ],
  "event": [],
  "typedef": [],
  "external": []
}
```

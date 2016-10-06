1\. Say you have a CommonJS module you'd like to document.

```js
function add (a, b) {
  return a + b
}

module.exports = add
```

2\. Given that jsdoc2md only generates markdown for **documented** identifiers and modules, you must document each identifier you want to appear in output - including the module. Therefore, **you must use `@module` at the top of file to document the module**.

```js
/**
 * A module for adding two values.
 * @module add-two-values
 */

/**
 * Add two values.
 */
function add (a, b) {
  return a + b
}

module.exports = add
```

3\. Still, the `add` function above will be documented as an inner of the module - we want it to be documented as the exported value. So, we explicitly declare it as exported by marking it as an `@alias` of the module:

```js
/**
 * A module for adding two values.
 * @module add-two-values
 */

/**
 * Add two values.
 * @alias module:add-two-values
 */
function add (a, b) {
  return a + b
}

module.exports = add
```

4\. This file will now appear in jsdoc2md output. Without the `@module` tag it will not appear.













1\. Say you have a documented function you'd like to export.

```js
/**
 * Add two values.
 */
function add (a, b) {
  return a + b
}
```

2\. Given that jsdoc2md **only** generates markdown for documented identifiers and modules, **you must use `@module` at the top of file to document the module**.

```js
/**
 * A module for adding two values.
 * @module add-two-values
 */

/**
 * Add two values.
 */
function add (a, b) {
  return a + b
}
```

3\. Finally, export `add` by assigning it to `module.exports`.

```js
module.exports = add
```


4\. This file will now appear in jsdoc2md output. Without the `@module` tag it will not appear.

## What not to do

1\. Never document `module.exports` or `exports` directly. It doesn't work.  So, avoid this:

```js
/**
 * Add two values.
 */
module.exports = function add (a, b) {
  return a + b
}
```

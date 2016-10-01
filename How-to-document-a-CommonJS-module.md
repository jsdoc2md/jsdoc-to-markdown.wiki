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

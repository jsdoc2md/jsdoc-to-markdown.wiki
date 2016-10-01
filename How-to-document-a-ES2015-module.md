1\. Say you have a documented function you'd like to export.

```js
/**
 * Add two values.
 */
function add (a, b) {
  return a + b
}
```

2\. Add `export default` to declare `add` is the exported value (or assign it to `module.exports` if using CommonJS) - the file is now a module. Given that jsdoc2md **only** generates markdown for documented identifiers and modules, **you must use `@module` to document the module**.

```js
/**
 * A module for adding two values.
 * @module add-two-values
 */

/**
* Add two values.
 */
exports default function add () {
  return a + b
}
```

3\. This file will now appear in jsdoc2md output. Without the `@module` tag it will not appear.

1\. Say you have a documented function you'd like to export.

```js
/**
 * Useful function.
 */
function something () {
  return 'yeah?'
}
```

2\. Add `export default` to declare `something` is the exported value - the file is now a module. Given that jsdoc2md only generates markdown for documented identifiers and modules, you must now use `@module` to document the module.

```js
/**
 * Exporting a function directly.
 * @module es6-module
 */

/**
 * Useful function.
 */
exports default function something () {
  return 'yeah?'
}
```

3\. This file will now appear in jsdoc2md output.
1\. Say you have a ES2015 module you'd like to document.

```js
export default function add (a, b) {
  return a + b
}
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
export default function add (a, b) {
  return a + b
}
```

3\. This file will now appear in jsdoc2md output. Without the `@module` tag it will not appear.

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

1\. Say you have a ES2015 module you'd like to document.

```js
export const pi = 3.14

export function add (a, b) {
  return a + b
}

export function subtract (a, b) {
  return a - b
}
```

2\. Given that jsdoc2md only generates markdown for **documented** identifiers and modules, you must document each identifier you want to appear in output - including the module. Therefore, **you must use `@module` at the top of the file to document the module**.

```js
/**
 * @module maths
 */

/**
 * exported number
 */
export const pi = 3.14

/**
 * Add two values.
 */
export function add (a, b) {
  return a + b
}

/**
 * Subtraction.
 */
export function subtract (a, b) {
  return a - b
}
```

3\. This file will now appear in jsdoc2md output (without the `@module` tag it will not appear):

## maths

* [maths](#module_maths)
    * [.pi](#module_maths.pi)
    * [.add()](#module_maths.add)
    * [.subtract()](#module_maths.subtract)

### maths.pi
exported number

**Kind**: static constant of <code>[maths](#module_maths)</code>  

### maths.add()
Add two values.

**Kind**: static method of <code>[maths](#module_maths)</code>  

### maths.subtract()
Subtraction.

**Kind**: static method of <code>[maths](#module_maths)</code>  

-

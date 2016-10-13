1\. Say your module exports variable, class or function identifiers:

```js
/**
 * @module example
 */

/**
* @type {number}
*/
var one = 1

/**
 * A method
 */
function two () {}

exports.one = one
exports.two = two
```

2\. As the two inner declarations have documentation, they are shown in the output (not the `exports` expressions, as they are not documented):

* * *

## example

* [example](#module_example)
    * [~one](#module_example..one) : <code>number</code>
    * [~two()](#module_example..two)

### example~one : <code>number</code>
**Kind**: inner property of <code>[example](#module_example)</code>

### example~two()
A method

**Kind**: inner method of <code>[example](#module_example)</code>
* * *

3\. To correctly represent those inner declarations as the exported values, we need to set `@alias` tags:

```js
/**
 * @module example
 */

/**
* @type {number}
* @alias module:example.one
*/
var one = 1

/**
 * @type {number}
 * @alias module:example.two
 */
var two = 2

exports.one = one
exports.two = two
```

4\. Using the `@static` tag also works, and looks cleaner:

```js
/**
 * @module example
 */

/**
* @type {number}
* @static
*/
var one = 1

/**
 * @type {number}
 * @static
 */
var two = 2

exports.one = one
exports.two = two
```

5\. Now the output looks more realistic:

* * *
<a name="module_example"></a>

## example

* [example](#module_example)
    * [.one](#module_example.one) : <code>number</code>
    * [.two](#module_example.two) : <code>number</code>

<a name="module_example.one"></a>

### example.one : <code>number</code>
**Kind**: static property of <code>[example](#module_example)</code>
<a name="module_example.two"></a>

### example.two : <code>number</code>
**Kind**: static property of <code>[example](#module_example)</code>
* * *


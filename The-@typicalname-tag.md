1\. Say you wrote Underscore.

```js
/**
 * @module underscore
 */

/**
 * Find something where.
 */
exports.findWhere = function () {}

/**
 * Flatten an array.
 */
exports.flatten = function () {}
```

2\. In the output, all method signatures start with `underscore.`:

* * *

## underscore

* [underscore](#module_underscore)
    * [.findWhere()](#module_underscore.findWhere)
    * [.flatten()](#module_underscore.flatten)

### underscore.findWhere()
Find something where.

**Kind**: static method of <code>[underscore](#module_underscore)</code>
<a name="module_underscore.flatten"></a>

### underscore.flatten()
Flatten an array.

**Kind**: static method of <code>[underscore](#module_underscore)</code>

* * *

3\. But nobody writes `underscore.`, typically they write `_.`. To reflect this, use the jsdoc2md-specific `@typicalname` tag:

```js
/**
 * @module underscore
 * @typicalname _
 */

/**
 * Find something where.
 */
exports.findWhere = function () {}

/**
 * Flatten an array.
 */
exports.flatten = function () {}
```

4\. Now the output looks more realistic:

* * *

## underscore

* [underscore](#module_underscore)
    * [.findWhere()](#module_underscore.findWhere)
    * [.flatten()](#module_underscore.flatten)

### _.findWhere()
Find something where.

**Kind**: static method of <code>[underscore](#module_underscore)</code>

### _.flatten()
Flatten an array.

**Kind**: static method of <code>[underscore](#module_underscore)</code>

* * *

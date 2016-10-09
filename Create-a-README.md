jsdoc2md currently uses [handlebars](http://handlebarsjs.com/) to generate the output, the partials and helpers involved in creating the output are managed by the [dmd](https://github.com/jsdoc2md/dmd) project.

The default template content is simply `'{{>main}}'`, which renders the output of [this handlebars partial](https://github.com/jsdoc2md/dmd/blob/master/partials/main.hbs). So, a README template could be created by dropping `{{>main}}` into your standard README structure. Step by step tutorial:

1\. Create a file name README.hbs with this content.

```markdown
[![view on npm](http://img.shields.io/npm/v/example.svg)](https://www.npmjs.org/package/example)

{{>main}}

* * *

&copy; 1942-2016 Muhammad Ali
```

2\. Write some documented source code, e.g.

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

3\. Use the custom template by passing its filename to the `--template` option:

```
$ jsdoc2md --template README.hbs --files example.js
```


4\. Output:

* * *

[![view on npm](http://img.shields.io/npm/v/example.svg)](https://www.npmjs.org/package/example)

<a name="module_add-two-values"></a>

## add-two-values
A module for adding two values.

<a name="exp_module_add-two-values--add"></a>

### add() ⏏
Add two values.

**Kind**: Exported function

* * *

&copy; 1942-2016 Muhammad Ali
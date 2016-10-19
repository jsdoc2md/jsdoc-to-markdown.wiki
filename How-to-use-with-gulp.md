1\. Install jsdoc2md in your project. For the async example below I'm also using [fs-then-native](https://github.com/75lb/fs-then-native).
```
$ npm i jsdoc-to-markdown fs-then-native --save-dev
```

2\. Add a simple task to your gulpfile.js (consult the [API docs](https://github.com/jsdoc2md/jsdoc-to-markdown/blob/master/docs/API.md#jsdoc2mdrenderoptions--promise) for instructions how to use `jsdoc2md.render`)

```js
gulp.task('docs', function () {
  const fs = require('fs-then-native')
  const jsdoc2md = require('jsdoc-to-markdown')

  return jsdoc2md.render({ files: 'lib/*.js' })
    .then(output => fs.writeFile('api.md', output))
    .catch(err => {
      console.error(err.stack)
    })
})
```

3\. Or, the synchronous equivalent (node v0.12.0 and over):

```js
gulp.task('docs', function () {
  const fs = require('fs')
  const jsdoc2md = require('jsdoc-to-markdown')

  const output = jsdoc2md.renderSync({ files: 'lib/*.js' })
  fs.writeFileSync('docs/api.md', output)
})
```

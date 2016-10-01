## As an `npm run` task
This is the most lightweight way to add the task - no additional task-running software required. First:
```sh
$ npm install jsdoc-to-markdown --save-dev
```

Then, in the `"scripts"` section of `package.json`, add a `docs` task. For example:
```json
{
  "scripts": {
    "docs": "jsdoc2md lib/*.js > api.md"
  }
}
```
Now, project documentation is generated like so:

```sh
$ npm run docs
```

## As a grunt task
See [grunt-jsdoc-to-markdown](https://github.com/jsdoc2md/grunt-jsdoc-to-markdown).

## As a gulp task
See [here](https://github.com/jsdoc2md/jsdoc-to-markdown/wiki/How-to-use-with-gulp).


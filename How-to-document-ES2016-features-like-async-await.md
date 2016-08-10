1. Install these modules:
```sh
$ npm i jsdoc-babel babel-preset-es2015 babel-plugin-transform-async-to-generator
```

2. Create this jsdoc config file:
```json
{
  "plugins": ["node_modules/jsdoc-babel"],
  "babel": {
    "presets": [ "es2015" ],
    "plugins": [ "transform-async-to-generator" ]
  }
}
```

3. Run jsdoc2md like this: (use `--conf` for jsdoc2md@<v2)
```sh
$ jsdoc2md --configure jsdoc.json lib/your-code.js
```

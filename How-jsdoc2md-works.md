This is how the main use case (render documentation) works:

1. User runs `jsdoc2md example.js`, command line options are parsed (using [command-line-args](https://github.com/75lb/command-line-args).
3. [jsdoc-api](https://github.com/jsdoc2md/jsdoc-api) is used to obtain the raw jsdoc data for the input source code provided.
4. this data is transformed into something suitable for passing into a template by [jsdoc-parse](https://github.com/jsdoc2md/jsdoc-parse) (which also adds support for the jsdoc2md-specific tags like `@typicalname`, `@done`, `@category` etc).
5. the resulting template data is passed into [dmd](https://github.com/jsdoc2md/dmd) (the default output template). This output is returned to the user.

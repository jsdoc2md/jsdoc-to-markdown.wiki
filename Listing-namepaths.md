1\. If you're not sure what the [**namepath**](http://usejsdoc.org/about-namepaths.html) for a given identifier is, run `jsdoc2md --namepaths` against your code for a full list:

```
$ jsdoc2md src/lib/jsdoc-to-markdown.js --namepaths
{
  "module": [
    "module:jsdoc-to-markdown"
  ],
  "class": [
    "module:jsdoc-to-markdown"
  ],
  "constructor": [],
  "mixin": [],
  "member": [],
  "namespace": [],
  "constant": [],
  "function": [
    "module:jsdoc-to-markdown#render",
    "module:jsdoc-to-markdown#getTemplateData",
    "module:jsdoc-to-markdown#getJsdocData",
    "module:jsdoc-to-markdown#clear",
    "module:jsdoc-to-markdown#getNamepaths",
    "module:jsdoc-to-markdown#renderSync",
    "module:jsdoc-to-markdown#getTemplateDataSync",
    "module:jsdoc-to-markdown#getJsdocDataSync"
  ],
  "event": [],
  "typedef": [],
  "external": []
}
```

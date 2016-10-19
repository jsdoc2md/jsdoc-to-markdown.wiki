1\. If you're writing a custom output template (for use with `--template`) it's possible to pick and choose exactly which class/function/module/etc identifiers appear in the output. To achieve this there are several [block helpers](http://handlebarsjs.com/block_helpers.html) you can use, the "selector helpers":

* `{{#globals}}` - Iterates over each identifier in global scope
* `{{#modules}}` - Iterates over each module
* `{{#classes}}` - Iterates over each class
* `{{#functions}}` - Iterates over each function
* `{{#identifiers}}` - Iterates over all identifiers
* `{{#orphans}}` - Iterates over all identifiers with no parent (modules and globals)
* `{{#module}}` - Picks a single module
* `{{#class}}` - Picks a single class
* `{{#function}}` - Picks a single function
* `{{#namespace}}` - Picks a single namespace
* `{{#enum}}` - Picks a single enum
* `{{#identifier}}` - Picks a single identifier

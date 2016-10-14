1. jsdoc2md offers a `@done` tag to complement the [existing jsdoc `@todo` tag](http://usejsdoc.org/tags-todo.html) making todo lists possible. For example, this source code:

```js
/**
 * @todo Write the documentation.
 * @todo Implement this function.
 */
function add () {}

/**
 * @todo Write the documentation.
 * @todo Implement this function.
 * @done this one is done
 * @done finished
 */
function subtract () {}

/**
 * @done this one is done
 * @done finished
 */
function multiply () {}
```

2\. Outputs this: 

## add()
**Kind**: global function  
**Todo**

- [ ] Write the documentation.
- [ ] Implement this function.

## subtract()
**Kind**: global function  
**Todo**

- [ ] Write the documentation.
- [ ] Implement this function.
- [x] this one is done
- [x] finished

## multiply()
**Kind**: global function  
**Todo**

- [x] this one is done
- [x] finished


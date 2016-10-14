1\. Say you extended and documented the TestRunner class:

```js
/**
 * @extends {TestRunner}
 */
class Runner extends TextRunner {
  /**
   * My opinion of how tests should be done.
   */
  test () {}
}
```

2\. Your output will look like this: 

## Runner ⇐ <code>TestRunner</code>
**Kind**: global class  
**Extends:** <code>TestRunner</code>  

### runner.test()
My opinion of how tests should be done.

**Kind**: instance method of <code>[Runner](#Runner)</code>  

-

3\. It would be useful if the `TestRunner` base class reference was hyperlinked to its documentation. To achieve this, create an [`@external`](http://usejsdoc.org/tags-external.html) tag anywhere in your source with an associated `@see` tag containing the link:

```
/**
 * @external TestRunner
 * @see https://github.com/75lb/test-runner
 */
```

4\. Now, point the `@extends` reference to the new external tag's [namepath](http://usejsdoc.org/about-namepaths.html). The final source looks like this: 

```js
/**
 * @extends {external:TestRunner}
 */
class Runner extends TextRunner {
  /**
   * My opinion of how tests should be done.
   */
  test () {}
}

/**
 * @external TestRunner
 * @see https://github.com/75lb/test-runner
 */
```

5\. And here's the output - now we have links to the `TestRunner` documentation.

## Runner ⇐ <code>[TestRunner](https://github.com/75lb/test-runner)</code>
**Kind**: global class  
**Extends:** <code>[TestRunner](https://github.com/75lb/test-runner)</code>  

### runner.test()
My opinion of how tests should be done.

**Kind**: instance method of <code>[Runner](#Runner)</code>  

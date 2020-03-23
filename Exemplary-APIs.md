Links to generated examples.

## Generated README Examples

These examples all generate custom README files, passing a handlebars template to `--template`.

<table>
  <thead>
    <tr><th>Project</th><th>Notes</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/75lb/handbrake-js">handbrake-js</a></td>
      <td>
        <p>A module exposing two methods and an inner class. Demonstrates documenting events, linked types and use of <code>@external</code> combined with <code>@see</code>.The API docs are inserted into <a href="https://github.com/75lb/handbrake-js/blob/master/README.hbs">this README template</a> by this command: <br>
        <code>$ jsdoc2md --template jsdoc2md/README.hbs lib/*.js</code></p>
      </td>
    </tr>
    <tr>
      <td><a href="https://github.com/75lb/command-line-args">command-line-args</a></td>
      <td>Demonstrates documentation of a <strong><code>@module</code></strong> exporting a ES2015 class, the <strong><code>@typicalname</code></strong>, <strong><code>@throws</code></strong> and <strong><code>@alias</code></strong> tags.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/75lb/array-tools#api-reference">array-tools</a></td>
      <td>Very simple module exporting a collection of static methods. Demonstrates use of <strong><code>@example</code></strong> and  <strong><code>@category</code></strong> to group identifiers in the member-list.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/jesucarr/tokenbucket">jesucarr/tokenbucket</a></td>
      <td>Demonstrates <strong><code>--param-list-format list</code></strong> and the documentation of Promises using the <strong><code>@fulfil</code></strong> and <strong><code>@reject</code></strong> tags.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/75lb/ansi-escape-sequences">ansi-escape-sequences</a></td>
      <td>Demonstrates usage of <strong><code>@enum {type}</code></strong> (rendered in table format).</td>
    </tr>
  </tbody>
</table>

## In the wild

Feel free to send me a link to your docs.

* [EmergingTechnologyAdvisors/node-serialport](https://github.com/EmergingTechnologyAdvisors/node-serialport)
* [apache/cordova-plugin-camera](https://github.com/apache/cordova-plugin-camera) (customised)
* [Polymer/polymer-analyzer](https://github.com/Polymer/polymer-analyzer/blob/master/API.md)
* [Google/eddystone](https://github.com/google/eddystone/tree/master/libraries/javascript/eddystone-advertising)
* [websockets/ws](https://github.com/websockets/ws/blob/master/doc/ws.md)
* [wikimedia/node-rdkafka](https://github.com/wikimedia/node-rdkafka/blob/master/docs/api.md)
* [noodlefrenzy/node-amqp10](https://github.com/noodlefrenzy/node-amqp10/tree/master/api) (massive, tables, ascii diagrams)
* [IBM-Bluemix/gp-js-client](https://github.com/IBM-Bluemix/gp-js-client)
* [alexmingoia/koa-router](https://github.com/alexmingoia/koa-router)
* [IjzerenHein/famous-map](https://github.com/IjzerenHein/famous-map)
* [devicehive/devicehive-javascript](https://github.com/devicehive/devicehive-javascript)
* [dc-js/dc.js](https://github.com/dc-js/dc.js/blob/develop/web/docs/api-latest.md) (massive)
* [alexindigo/multibundle-mapper](https://github.com/alexindigo/multibundle-mapper) (use of `--private`)
* [AndyOGo/gulp-pilot](https://github.com/AndyOGo/gulp-pilot) (uses `@example` captions and custom tags)

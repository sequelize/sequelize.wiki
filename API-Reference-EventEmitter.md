The EventEmitter is returned from all asynchronous Sequelize calls - So almost all of them.

`require('sequelize').Utils.CustomEventEmitter`

- [new EventEmitter](API-Reference-EventEmitter#wiki-constructor)
- **Methods**
  - [run](API-Reference-EventEmitter#wiki-run)
  - [emit](API-Reference-EventEmitter#wiki-emit)
  - [success](API-Reference-EventEmitter#wiki-success)
  - [error](API-Reference-EventEmitter#wiki-error)
  - [done](API-Reference-EventEmitter#wiki-done)
  - [then](API-Reference-EventEmitter#wiki-then)
  - [proxy](API-Reference-EventEmitter#wiki-proxy)

<a name="constructor" />
#### `new EventEmitter([Function onRun])` {EventEmitter}

### Methods ###
<a name="run" />
#### `run` {this} ####
Runs the function passed to the constructor deferred.

<a name="emit" />
#### `emit(String event, [* value, * value, ...])` {this}

<a name="success" />
#### `success(Function onSuccess)` {this}

<a name="error" />
#### `error(Function onError)` {this}

<a name="done" />
#### `done(Function onSuccess, Function onError)` {this}

<a name="then" />
#### `then(Function onFulfilled, Function onRejected)` {[Promise](https://github.com/petkaantonov/bluebird)} ####

<a name="proxy" />
#### `proxy(EventEmitter emitter[, Object options])` {this}

Proxies events from the current emitter to the targeted emitter. Useful for nested emitters.
`options` in an object with the following possible properties:

- `events`: defaults to `['success', 'error', 'sql']` - Determines which events to proxy
- `skipEvents`: defaults to `[]` - Determined which events not to proxy
The EventEmitter is returned from all asynchronous Sequelize calls - So almost all of them.

Extends from [node.js EventEmitter](http://nodejs.org/api/events.html)

`require('sequelize').Utils.CustomEventEmitter`

- [new EventEmitter([Function onRun])](API-Reference-EventEmitter#wiki-constructor)
- [.run()](API-Reference-EventEmitter#wiki-run)
- [.emit(String event[, * value, * value, ...])](API-Reference-EventEmitter#wiki-emit)
- [.success.success(Function onSuccess)](API-Reference-EventEmitter#wiki-success)
- [.error(Function onError)](API-Reference-EventEmitter#wiki-error)
- [.done(Function onSuccess, Function onError)](API-Reference-EventEmitter#wiki-done)
- [.then(Function onFulfilled, Function onRejected)](API-Reference-EventEmitter#wiki-then)
- [.spread(Function onFulfilled, Function onRejected)](API-Reference-EventEmitter#wiki-spread)
- [.proxy(EventEmitter emitter[, Object options])](API-Reference-EventEmitter#wiki-proxy)

<a name="constructor" />
#### `new EventEmitter([Function onRun])` {EventEmitter}

<a name="run" />
#### `.run` {this} ####
Runs the function passed to the constructor deferred.

<a name="emit" />
#### `.emit(String event, [* value, * value, ...])` {this}

<a name="success" />
#### `.success(Function onSuccess)` {this}

Calls `onSuccess` with the result when a `success` event is emitted. Should not, but can be called more than once.

```
emitter.success(function (result) {
  //...
});
```

<a name="error" />
#### `.error(Function onError)` {this}

Calls `onError` with an error when a `error` event is emitted. Should not, but can be called more than once.

```
emitter.error(function (err) {
  //...
});
```
<a name="done" />
#### `.done(Function onDone)` {this}

Calls `onDone` with error as the first argument when a `error` event is emitted, or a result as the second argument when a `success` event is emitted. Should not, but can be called more than once.

```
emitter.done(function (err, result) {
  //...
});
```

<a name="then" />
#### `.then(Function onFulfilled, Function onRejected)` {[Promise](https://github.com/petkaantonov/bluebird)} ####

<a name="spread" />
#### `.spread(Function onFulfilled, Function onRejected)` {[Promise](https://github.com/petkaantonov/bluebird)} ####

As opposed to then, spread the onFulfilled function of spread can accept multiple arguments. This is useful for things like findOrCreate, which returns both the entity, and a boolean indicating whether it was found or created.

<a name="proxy" />
#### `.proxy(EventEmitter emitter[, Object options])` {this}

Proxies events from the current emitter to the targeted emitter. Useful for nested emitters.
`options` in an object with the following possible properties:

- `events`: defaults to `['success', 'error', 'sql']` - Determines which events to proxy
- `skipEvents`: defaults to `[]` - Determines which events not to proxy


<a name="EventEmitter" />

### Class EventEmitter

The EventEmitter is returned from all asynchronous Sequelize calls - So almost all of them.
The emitter provides a lovely mix of native node.js `EventEmitter` and promise methods.

There are several different syntaxes for attaching listeners to the emitter:

```js
Model.find(...).on('success', function (dao) {
  // Using it as a regular node emitter
})

Model.find(...).success(function (dao) {
  // Using the shortcut methods
})

Model.find(...).done(function (err, dao) {
  // Using the done method, which is called both if the operation succeeds, 
  // and if it fails. On success, the err argument will be null
})

Model.find(...).then(function (dao) {
  // Using the emitter as a promise. The first function is the success handler, 
  // and the second is the error handler. 
}, function (err) {

})
```

### Mixes:
* [http://nodejs.org/api/events.html#events_class_events_eventemitter](http://nodejs.org/api/events.html#events_class_events_eventemitter)

### Members:
* [CustomEventEmitter(fct)](#CustomEventEmitter)
* [run()](#run)
* [emit(type, value(s)*)](#emit)
* [success(onSuccess)](#success)
* [error(onError)](#error)
* [done(onDone)](#done)
* [sql(onSQL)](#sql)
* [proxy(emitter, [options])](#proxy)
* [then(onFulfilled, onRejected)](#then)
* [spread(onFulfilled, onRejected)](#spread)
* [catch(onRejected)](#catch)

**Deprecated** The query chainer is deprecated, and due for removal soon. Please use [promises](API-Reference-Promise) instead!

======

<a name="CustomEventEmitter" />

### `new CustomEventEmitter(fct)`

Create a new emitter instance.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| fct | function | A function that this emitter should run. The function is called with the emitter as first argument and as context |

======

<a name="run" />

#### `run()`  -> `this` 

Run the function that was passed when the emitter was instantiated.

======

<a name="emit" />

#### `emit(type, value(s)*)` 

Emit an event from the emitter

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| type | string | The type of event |
| value(s)* | any | All other arguments will be passed to the event listeners |

======

<a name="success" />

#### `success(onSuccess)`  -> `this` 

Listen for success events.

```js
emitter.success(function (result) {
 //...
});
```

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| onSuccess | function |  |

__Aliases:__ *ok*

======

<a name="error" />

#### `error(onError)`  -> `this` 

Listen for error events

```js
emitter.error(function (err) {
 //...
});
```

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| onError | function |  |

__Aliases:__ *fail, failure*

======

<a name="done" />

#### `done(onDone)`  -> `this` 

Listen for both success and error events.

```js
emitter.done(function (err, result) {
 //...
});
```

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| onDone | function |  |

__Aliases:__ *complete*

======

<a name="sql" />

#### `sql(onSQL)`  -> `this` 

Attach a function that is called every time the function that created this emitter executes a query.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| onSQL | function |  |

======

<a name="proxy" />

#### `proxy(emitter, [options])`  -> `this` 

Proxy every event of this event emitter to another one.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| emitter | EventEmitter | The event emitter that should receive the events. |
| [options] | Object |  |
| [options.events] | Array | An array of the events to proxy. Defaults to sql, error and success |

======

<a name="then" />

#### `then(onFulfilled, onRejected)`  -> `Bluebird.Promise` 

Attach listeners to the emitter, promise style.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| onFulfilled | Function | The function to call if the promise is fulfilled (if the emitter emits success). Note that this function will always only be called with one argument, as per the promises/A spec. For functions that emit multiple arguments (e.g. findOrCreate) see `spread` |
| onRejected | Function |  |

======

<a name="spread" />

#### `spread(onFulfilled, onRejected)`  -> `Bluebird.Promise` 

Attach listeners to the emitter, promise style. This listener will recieve all arguments emitted by the emitter, as opposed to `then` which will only recieve the first argument.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| onFulfilled | Function | The function to call if the promise is fulfilled (if the emitter emits success). |
| onRejected | Function |  |

======

<a name="catch" />

#### `catch(onRejected)`  -> `Bluebird.Promise` 

Shorthand for `then(null, onRejected)`

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| onRejected | Function |  |

======

_This document is automatically generated based on source code comments. Please do not edit it directly, as your changes will be ignored. Please write on <a href="irc://irc.freenode.net/#sequelizejs">IRC</a>, open an issue or a create a pull request if you feel something can be improved. For help on how to write source code documentation see [JSDoc](http://usejsdoc.org) and [markdox](https://github.com/cbou/markdox)_

_This documentation was automagically created on Fri May 16 2014 16:09:51 GMT+0200 (CEST)_


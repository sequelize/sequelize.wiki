<a name="Promise" />

### Class Promise

A slightly modified version of bluebird promises. This means that, on top of the methods below, you can also call all the methods listed on the link below.

The main difference is that sequelize promises allows you to attach a listener that will be called with the generated SQL, each time a query is run.

### Mixes:
* [https://github.com/petkaantonov/bluebird/blob/master/API.md](https://github.com/petkaantonov/bluebird/blob/master/API.md)

### NameScope
Sequelize.Utils.Promise

### New Promise
``new Sequelize.Utils.Promise(Function<Function resolve, Function reject> resolver)``

### Example
```javascript
function FindOne (uid){
  return User.find(uid).then(function(user){
      return new Sequelize.Utils.Promise(function(resolve,reject){
           if (user === null){
               reject(new Error("UID is not extsis"));
           }else{
                resolve(user);
           }
      })
  });
}
```

### Members:
* [on(evt, fct)](#on)
* [emit(type, value(s)*)](#emit)
* [success(onSuccess)](#success)
* [error(onError)](#error)
* [done(onDone)](#done)
* [sql(onSQL)](#sql)
* [proxy(promise, [options])](#proxy)

======

<a name="on" />

#### `on(evt, fct)` 

Listen for events, event emitter style. Mostly for backwards compat. with EventEmitter

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| evt | String |  |
| fct | Function |  |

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
promise.success(function (result) {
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
promise.error(function (err) {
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
promise.done(function (err, result) {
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

#### `proxy(promise, [options])`  -> `this` 

Proxy every event of this promise to another one.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| promise | SequelizePromise | The promise that should receive the events. |
| [options] | Object |  |
| [options.events] | Array | An array of the events to proxy. Defaults to sql, error and success |

======

_This document is automatically generated based on source code comments. Please do not edit it directly, as your changes will be ignored. Please write on <a href="irc://irc.freenode.net/#sequelizejs">IRC</a>, open an issue or a create a pull request if you feel something can be improved. For help on how to write source code documentation see [JSDoc](http://usejsdoc.org) and [markdox](https://github.com/cbou/markdox)_

_This documentation was automagically created on Mon May 05 2014 10:40:51 GMT+0200 (CEST)_

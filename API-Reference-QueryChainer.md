

<a name="QueryChainer" />

### Class QueryChainer

The sequelize query chainer allows you to run several queries, either in parallel or serially, and attach a callback that is called when all queries are done.

### Members:
* [add(emitterOrKlass, [method], [params], [options])](#add)
* [run()](#run)
* [runSerially([options])](#runSerially)

**Deprecated** The query chainer is deprecated, and due for removal soon. Please use [promises](API-Reference-Promise) instead!

======

<a name="add" />

#### `add(emitterOrKlass, [method], [params], [options])`  -> `this` 

Add an query to the chainer. This can be done in two ways - either by invoking the method like you would normally, and then adding the returned emitter to the chainer, or by passing the
class that you want to call a method on, the name of the method, and its parameters to the chainer. The second form might sound a bit cumbersome, but it is used when you want to run
queries in serial.

*Method 1:*
```js
chainer.add(User.findAll({
  where: {
    admin: true
  },
  limit: 3
}))
chainer.add(Project.findAll())
chainer.run().done(function (err, users, project) {

})
```

*Method 2:*
```js
chainer.add(User, 'findAll', {
  where: {
    admin: true
  },
  limit: 3
})
chainer.add(Project, 'findAll')
chainer.runSerially().done(function (err, users, project) {

})
```

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| emitterOrKlass | EventEmitter&#124;Any |  |
| [method] | String |  |
| [params] | Object |  |
| [options] | Object |  |

======

<a name="run" />

#### `run()`  -> `EventEmitter` 

Run the query chainer. In reality, this means, wait for all the added emtiters to finish, since the queries began executing as soon as you invoked their methods.

======

<a name="runSerially" />

#### `runSerially([options])`  -> `EventEmitter` 

Run the chainer serially, so that each query waits for the previous one to finish before it starts.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| [options] | Object |  |
| [options.skipOnError=false] | Object | If set to true, all pending emitters will be skipped if a previous emitter failed |

======

_This document is automatically generated based on source code comments. Please do not edit it directly, as your changes will be ignored. Please write on <a href="irc://irc.freenode.net/#sequelizejs">IRC</a>, open an issue or a create a pull request if you feel something can be improved. For help on how to write source code documentation see [JSDoc](http://usejsdoc.org) and [markdox](https://github.com/cbou/markdox)_

_This documentation was automagically created on Sun Aug 10 2014 22:52:22 GMT+0200 (CEST)_


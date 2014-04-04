

<a name="Hooks" />

### Mixin Hooks

Hooks are function that are called before and after  (bulk-) creation/updating/deletion and validation. Hooks can be added to you models in three ways:

1. By specifying them as options in `sequelize.define`
2. By calling `hook()` with a string and your hook handler function
3. By calling the function with the same name as the hook you want

```js
// Method 1
sequelize.define(name, { attributes }, { 
  hooks: {
    beforeBulkCreate: function () {
      // can be a single function
    },
    beforeValidate: [
      function () {},
      function() {} // Or an array of several
    ]
  }
})

// Method 2
Model.hook('afterDestroy', function () {})

// Method 3
Model.afterBulkUpdate(function () {})
```

See:
* [Sequelize#define](API-Reference-BETA-Sequelize#define)

======

<a name="addHook" />

#### `addHook(hooktype, [name], fn)` 

Add a hook to the model

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| hooktype | String |  |
| [name] | String | Provide a name for the hook function. This serves no purpose, other than the ability to be able to order hooks based on some sort of priority system in the future. |
| fn | Function | The hook function |

__Aliases:__ *hook*

======

<a name="beforeValidate" />

#### `beforeValidate(name, fn)` 

A hook that is run before validation 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with instance, callback(err) |

======

<a name="afterValidate" />

#### `afterValidate(name, fn)` 

A hook that is run after validation 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with instance, callback(err) |

======

<a name="beforeCreate" />

#### `beforeCreate(name, fn)` 

A hook that is run before creating a single instance 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with attributes, callback(err) |

======

<a name="afterCreate" />

#### `afterCreate(name, fn)` 

A hook that is run after creating a single instance 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with attributes, callback(err) |

======

<a name="beforeDestroy" />

#### `beforeDestroy(name, fn)` 

A hook that is run before destroying a single instance  

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with instance, callback(err) |

__Aliases:__ *beforeDelete*

======

<a name="afterDestroy" />

#### `afterDestroy(name, fn)` 

A hook that is run after destroying a single instance

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with instance, callback(err) |

__Aliases:__ *afterDelete*

======

<a name="beforeUpdate" />

#### `beforeUpdate(name, fn)` 

A hook that is run before updating a single instance 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with instance, callback(err) |

======

<a name="afterUpdate" />

#### `afterUpdate(name, fn)` 

A hook that is run after updating a single instance

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with instance, callback(err) |

======

<a name="beforeBulkCreate" />

#### `beforeBulkCreate(name, fn)` 

A hook that is run before creating instances in bulk

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with instances, fields, callback(err) |

======

<a name="afterBulkCreate" />

#### `afterBulkCreate(name, fn)` 

A hook that is run after creating instances in bulk 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with instances, fields, callback(err) |

======

<a name="beforeBulkDestroy" />

#### `beforeBulkDestroy(name, fn)` 

A hook that is run before destroing instances in bulk 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with where, callback(err) |

======

<a name="afterBulkDestroy" />

#### `afterBulkDestroy(name, fn)` 

A hook that is run after destroying instances in bulk 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with where, callback(err) |

======

<a name="beforeBulkUpdate" />

#### `beforeBulkUpdate(name, fn)` 

A hook that is run after updating instances in bulk 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with attribute, where, callback(err) |

======

<a name="afterBulkUpdate" />

#### `afterBulkUpdate(name, fn)` 

A hook that is run after updating instances in bulk 

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String |  |
| fn | Function | A callback function that is called with attribute, where, callback(err) |

======

_This document is automatically generated based on source code comments. Please do not edit it directly, as your changes will be ignored. Please write on <a href="irc://irc.freenode.net/#sequelizejs">IRC</a>, open an issue or a create a pull request if you feel something can be improved. For help on how to write source code documentation see [JSDoc](http://usejsdoc.org) and [markdox](https://github.com/cbou/markdox)_

_This documentation was automagically created on Fri Apr 04 2014 20:29:45 GMT+0200 (CEST)_


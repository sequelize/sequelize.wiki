

<a name="Instance" />

### Class Instance

This class represents an single instance, a database row. You might see it referred to as both Instance and instance. You should not
instantiate the Instance class directly, instead you access it using the finder and creation methods on the model.

Instance instances operate with the concept of a `dataValues` property, which stores the actual values represented by the instance.
By default, the values from dataValues can also be accessed directly from the Instance, that is:
```js
instance.field
// is the same as
instance.get('field')
// is the same as
instance.getDataValue('field')
```
However, if getters and/or setters are defined for `field` they will be invoked, instead of returning the value from `dataValues`.
Accessing properties directly or using `get` is preferred for regular use, `getDataValue` should only be used for custom getters.

### Members:
* [isNewRecord](#isNewRecord)
* [Model](#Model)
* [sequelize](#sequelize)
* [isDeleted](#isDeleted)
* [values](#values)
* [isDirty](#isDirty)
* [primaryKeyValues](#primaryKeyValues)
* [getDataValue(key)](#getDataValue)
* [setDataValue(key, value)](#setDataValue)
* [get([key])](#get)
* [set(key, value, [options])](#set)
* [changed([key])](#changed)
* [previous(key)](#previous)
* [save([fields], [options])](#save)
* [reload([options])](#reload)
* [validate([options])](#validate)
* [updateAttributes(updates, options)](#updateAttributes)
* [destroy([options={}])](#destroy)
* [increment(fields, [options])](#increment)
* [decrement(fields, [options])](#decrement)
* [equals(other)](#equals)
* [equalsOneOf(others)](#equalsOneOf)
* [toJSON()](#toJSON)

See:
* [Sequelize#define for more information about getters and setters](API-Reference-Sequelize#define)

======

<a name="isNewRecord" />

#### `isNewRecord`  -> `Boolean` 

Returns true if this instance has not yet been persisted to the database

======

<a name="Model" />

#### `Model`  -> `Model` 

Returns the Model the instance was created from.

See:
* [Model](API-Reference-Model)

======

<a name="sequelize" />

#### `sequelize`  -> `Sequelize` 

A reference to the sequelize instance

See:
* [Sequelize](API-Reference-Sequelize)

======

<a name="isDeleted" />

#### `isDeleted`  -> `Boolean` 

If timestamps and paranoid are enabled, returns whether the deletedAt timestamp of this instance is set. Otherwise, always returns false.

======

<a name="values" />

#### `values`  -> `Object` 

Get the values of this Instance. Proxies to `this.get`

See:
* [Instance#get](API-Reference-Instance#get)

======

<a name="isDirty" />

#### `isDirty`  -> `Boolean` 

A getter for `this.changed()`. Returns true if any keys have changed.

See:
* [Instance#changed](API-Reference-Instance#changed)

======

<a name="primaryKeyValues" />

#### `primaryKeyValues`  -> `Object` 

Get the values of the primary keys of this instance.

======

<a name="getDataValue" />

#### `getDataValue(key)`  -> `any` 

Get the value of the underlying data value

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| key | String |  |

======

<a name="setDataValue" />

#### `setDataValue(key, value)` 

Update the underlying data value

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| key | String |  |
| value | any |  |

======

<a name="get" />

#### `get([key])`  -> `Object|any` 

If no key is given, returns all values of the instance, also invoking virtual getters.

If key is given and a field or virtual getter is present for the key it will call that getter - else it will return the value for key.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| [key] | String |  |

======

<a name="set" />

#### `set(key, value, [options])` 

Set is used to update values on the instance (the sequelize representation of the instance that is, remember that nothing will be persisted before you actually call `save`).
In its most basic form `set` will update a value stored in the underlying `dataValues` object. However, if a custom setter function is defined for the key, that function
will be called instead. To bypass the setter, you can pass `raw: true` in the options object.

If set is called with an object, it will loop over the object, and call set recursively for each key, value pair. If you set raw to true, the underlying dataValues will either be
set directly to the object passed, or used to extend dataValues, if dataValues already contain values.

When set is called, the previous value of the field is stored, so that you can later see which fields changed (see `changed`).

Set can also be used to build instances for associations, if you have values for those. TODO - mick should probably write something here about how includes in set works - perhaps also even some tests?

See:
* [Model#find for more information about includes](API-Reference-Model#find)

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| key | String&#124;Object |  |
| value | any |  |
| [options] | Object |  |
| [options.raw=false] | Boolean | If set to true, field and virtual setters will be ignored |
| [options.reset=false] | Boolean | Clear all previously set data values |
| [options.include] | Object |  |

__Aliases:__ *setAttributes*

======

<a name="changed" />

#### `changed([key])`  -> `Boolean|Array` 

If changed is called with a string it will return a boolean indicating whether the value of that key in `dataValues` is different from the value in `_previousDataValues`.

If changed is called without an argument, it will return an array of keys that have changed.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| [key] | String |  |

======

<a name="previous" />

#### `previous(key)`  -> `any` 

Returns the previous value for key from `_previousDataValues`.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| key | String |  |

======

<a name="save" />

#### `save([fields], [options])`  -> `Promise<this|Errors.ValidationError>` 

Validate this instance, and if the validation passes, persist it to the database.

On success, the callback will be called with this instance. On validation error, the callback will be called with an instance of `Sequelize.ValidationError`.
This error will have a property for each of the fields for which validation failed, with the error message for that field.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| [fields] | Array | An optional array of strings, representing database columns. If fields is provided, only those columns will be validation and saved. |
| [options] | Object |  |
| [options.fields] | Object | An alternative way of setting which fields should be persisted |
| [options.silent=false] | Boolean | If true, the updatedAt timestamp will not be updated. |
| [options.transaction] | Transaction |  |

======

<a name="reload" />

#### `reload([options])`  -> `Promise<this>` 

Refresh the current instance in-place, i.e. update the object with current data from the DB and return the same object.
This is different from doing a `find(Instance.id)`, because that would create and return a new instance. With this method,
all references to the Instance are updated with the new data and no new objects are created.

See:
* [Model#find](API-Reference-Model#find)

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| [options] | Object | Options that are passed on to `Model.find` |

======

<a name="validate" />

#### `validate([options])`  -> `Promise<undefined|Errors.ValidationError` 

Validate the attribute of this instance according to validation rules set in the model definition.

Emits null if and only if validation successful; otherwise an Error instance containing { field name : [error msgs] } entries.

See:
* [InstanceValidator ](API-Reference-InstanceValidator)

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| [options] | Object | Options that are passed to the validator |
| [options.skip] | Array | An array of strings. All properties that are in this array will not be validated |

======

<a name="updateAttributes" />

#### `updateAttributes(updates, options)`  -> `Promise<this>` 

This is the same as calling `setAttributes`, then calling `save`.

See:
* [Instance#setAttributes](API-Reference-Instance#setAttributes)
* [Instance#save](API-Reference-Instance#save)

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| updates | Object | See `setAttributes` |
| options | Object | See `save`  |

======

<a name="destroy" />

#### `destroy([options={}])`  -> `Promise<undefined>` 

Destroy the row corresponding to this instance. Depending on your setting for paranoid, the row will either be completely deleted, or have its deletedAt timestamp set to the current time.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| [options={}] | Object |  |
| [options.force=false] | Boolean | If set to true, paranoid models will actually be deleted  |

======

<a name="increment" />

#### `increment(fields, [options])`  -> `Promise` 

Increment the value of one or more columns. This is done in the database, which means it does not use the values currently stored on the Instance. The increment is done using a
```sql
SET column = column + X
```
query. To get the correct value after an increment into the Instance you should do a reload.

```js
instance.increment('number') // increment number by 1
instance.increment(['number', 'count'], { by: 2 }) // increment number and count by 2
instance.increment({ answer: 42, tries: 1}, { by: 2 }) // increment answer by 42, and tries by 1.
                                                       // `by` is ignored, since each column has its own value
```

See:
* [Instance#reload](API-Reference-Instance#reload)

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| fields | String&#124;Array&#124;Object | If a string is provided, that column is incremented by the value of `by` given in options. If an array is provided, the same is true for each column. If and object is provided, each column is incremented by the value given |
| [options] | Object |  |
| [options.by=1] | Integer | The number to increment by |
| [options.transaction=null] | Transaction |  |

======

<a name="decrement" />

#### `decrement(fields, [options])`  -> `Promise` 

Decrement the value of one or more columns. This is done in the database, which means it does not use the values currently stored on the Instance. The decrement is done using a
```sql
SET column = column - X
```
query. To get the correct value after an decrement into the Instance you should do a reload.

```js
instance.decrement('number') // decrement number by 1
instance.decrement(['number', 'count'], { by: 2 }) // decrement number and count by 2
instance.decrement({ answer: 42, tries: 1}, { by: 2 }) // decrement answer by 42, and tries by 1.
                                                       // `by` is ignored, since each column has its own value
```

See:
* [Instance#reload](API-Reference-Instance#reload)

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| fields | String&#124;Array&#124;Object | If a string is provided, that column is decremented by the value of `by` given in options. If an array is provided, the same is true for each column. If and object is provided, each column is decremented by the value given |
| [options] | Object |  |
| [options.by=1] | Integer | The number to decrement by |
| [options.transaction=null] | Transaction |  |

======

<a name="equals" />

#### `equals(other)`  -> `Boolean` 

Check whether all values of this and `other` Instance are the same

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| other | Instance |  |

======

<a name="equalsOneOf" />

#### `equalsOneOf(others)`  -> `Boolean` 

Check if this is eqaul to one of `others` by calling equals

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| others | Array |  |

======

<a name="toJSON" />

#### `toJSON()`  -> `object` 

Convert the instance to a JSON representation. Proxies to calling `get` with no keys. This means get all values gotten from the DB, and apply all custom getters.

See:
* [Instance#get](API-Reference-Instance#get)

======

_This document is automatically generated based on source code comments. Please do not edit it directly, as your changes will be ignored. Please write on <a href="irc://irc.freenode.net/#sequelizejs">IRC</a>, open an issue or a create a pull request if you feel something can be improved. For help on how to write source code documentation see [JSDoc](http://usejsdoc.org) and [markdox](https://github.com/cbou/markdox)_

_This documentation was automagically created on Sun Aug 10 2014 22:52:22 GMT+0200 (CEST)_


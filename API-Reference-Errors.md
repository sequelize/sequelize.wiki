

<a name="Errors" />

### Class Errors

Sequelize provides a host of custom error classes, to allow you to do easier debugging. All of these errors are exposed on the sequelize object and the sequelize constructor.
All sequelize errors inherit from the base JS error object.

### Members:
* [BaseError()](#BaseError)
* [ValidationError(message, [errors])](#ValidationError)
* [get(path)](#get)
* [errors](#errors)
* [ValidationErrorItem(message, type, path, value)](#ValidationErrorItem)

======

<a name="BaseError" />

### `new BaseError()`

The Base Error all Sequelize Errors inherit from.

__Aliases:__ *Error*

======

<a name="ValidationError" />

### `new ValidationError(message, [errors])`

Validation Error. Thrown when the sequelize validation has failed. The error contains an `errors` property,
which is an array with 1 or more ValidationErrorItems, one for each validation that failed.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| message | string | Error message |
| [errors] | Array | Array of ValidationErrorItem objects describing the validation errors |

======

<a name="get" />

#### `get(path)` 

Gets all validation error items for the path / field specified.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| path | string | The path to be checked for error items |

======

<a name="errors" />

#### `errors` 

An array of ValidationErrorItems

======

<a name="ValidationErrorItem" />

### `new ValidationErrorItem(message, type, path, value)`

Validation Error Item
Instances of this class are included in the `ValidationError.errors` property.

##### Params: 
| Name | Type | Description |
| ---- | ---- | ----------- |
| message | string | An error message |
| type | string | The type of the validation error |
| path | string | The field that triggered the validation error |
| value | string | The value that generated the error |

======

_This document is automatically generated based on source code comments. Please do not edit it directly, as your changes will be ignored. Please write on <a href="irc://irc.freenode.net/#sequelizejs">IRC</a>, open an issue or a create a pull request if you feel something can be improved. For help on how to write source code documentation see [JSDoc](http://usejsdoc.org) and [markdox](https://github.com/cbou/markdox)_

_This documentation was automagically created on Sun Aug 10 2014 22:52:22 GMT+0200 (CEST)_


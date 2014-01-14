Model instances are the results of `build`, `create`, `find`, `findAll` calls on [Model](API-Reference-Model)

- [.set(String key, * value[, Object options])](API-Reference-Instance#wiki-set)
- [.set(Object values[, Object options])](API-Reference-Instance#wiki-set)
- [.get(String key[, Object options])](API-Reference-Instance#wiki-get)
- [.get([Object options])](API-Reference-Instance#wiki-get)
- [.changed(String key)](API-Reference-Instance#wiki-changed)
- [.changed()](API-Reference-Instance#wiki-changed)
- [.previous(String key)](API-Reference-Instance#wiki-previous)
- [.save(Object options)](API-Reference-Instance#wiki-save)
- [.updateAttributes(Object values[, Object options])](API-Reference-Instance#wiki-update-attributes)
- [.destroy([Object options])](API-Reference-Instance#wiki-destroy)
- [.increment()](API-Reference-Instance#wiki-increment)
- [.decrement()](API-Reference-Instance#wiki-decrement)
- [.reload()](API-Reference-Instance#wiki-reload)
- [.toJSON()](API-Reference-Instance#wiki-toJSON)
- [.values](API-Reference-Instance#wiki-values)
- [.Model](API-Reference-Instance#wiki-model)

<a name="set" />
#### `.set(Object values [, Object options])` {void} ####
#### `.set(String key, * value [, Object options])` {void} ####

If `values` is an object and `raw` is `true` and no includes are in the Instance options, `set` will set `dataValues` to `values`, or extend it if it exists. Else `values` will be looped and a recursive `set` will be kalled with `key` and `value` from the hash.

If `set` is called with a `key` and a `value` and the key matches an include option, it will build the child include with the value. If raw is false and a field or virtual setter is present for the `key`, it will call the setter with (`value`, `key`) - else it will set instance value for key to `value`.

`options` in an object with the following possible properties:

- `raw`: defaults to `false` - If set to `true`, field and virtual setters will be ignored

<a name="get" />
#### `.get(String key [, Object options])` {*} ####
#### `.get([Object options])` {*} ####

If no `key` is given, and `raw` is `true` it will return all values of the instance - If `raw` is false it will loop through all values on the instance and call `get(key)`

If `key` is given and `raw` is false and a field or virtual getter is present for the key it will call the getter with `key` - else it will return the value for key.

`options` in an object with the following possible properties:

- `raw`: defaults to `false` - If set to `true`, field and virtual getters will be ignored

<a name="changed" />
#### `.changed(String key)` {Boolean} ####
#### `.changed()` {Array} ####

If `changed` is called with a `string` it will return `true`|`false` depending on if the value in `dataValues` is different from the values in `_previousDataValues`.

If `changed` is called without an argument, it will return an array of keys that have changed.

<a name="previous" />
#### `.previous(String key)` {Boolean} ####

Returns the previous value for `key` from  `_previousDataValues`.

<a name="toJSON" />
#### `.toJSON()` {*} ####

Returns `this.get()`

<a name="values" />
#### `.values` {*} ####

Returns `this.get()` - Backwards compatability mostly.

<a name="model" />
#### `.Model` {[Model](API-Reference-Model)} ####

Returns the Model the instance was created from.
Model instances are the results of `build`, `create`, `find`, `findAll` calls on [Model](API-Reference-Model)

- [.set(String key, * value[, Object options])](API-Reference-Instance#wiki-set)
- [.set(Object values[, Object options])](API-Reference-Instance#wiki-set)
- [.get(String key[, Object options])](API-Reference-Instance#wiki-get)
- [.get([Object options])](API-Reference-Instance#wiki-get)
- [.changed(String key)](API-Reference-Instance#wiki-changed)
- [.previous(String key)](API-Reference-Instance#wiki-previous)
- [.toJSON()](API-Reference-Instance#wiki-toJSON)
- [.save(Object options)](API-Reference-Instance#wiki-save)
- [.values](API-Reference-Instance#wiki-values)

### Methods ###
<a name="set" />
#### `set(Object values [, Object options])` {void} ####
#### `set(String key, * value [, Object options])` {void} ####

If `values` is an object and `raw` is true and no includes are in the Instance options, `set` will set `dataValues` to `values`, or extend it if it exists. Else `values` will be looped and a recursive `set` will be kalled with `key` and `value` from the hash.

If `set` is called with a `key` and a `value` and the key matches an include option, it will build the child include with the value. If raw is false and a field or virtual setter is present for the `key`, it will call the setter - else it will set `dataValues[key]` to `value`.

`options` in an object with the following possible properties:

- `raw`: defaults to `false` - If set to `true`, field and virtual setters will be ignored
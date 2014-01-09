- [build(Object values[, Object options])](API-Reference-Model#wiki-build)
- [create(Object values[, Object options])](API-Reference-Model#wiki-create)
- [findOne(Object options[, Object queryOptions])](API-Reference-Model#wiki-findOne)
- [findAll(Object options[, Object queryOptions]](API-Reference-Model#wiki-findAll)

### Methods ###
<a name="build" />
#### `build(Object values[, Object options])` {[Instance](API-Reference-Instance)} ####

Builds a new model instance. `values` is an object of key value pairs, must be defined but can be empty. `options` in an object with the following possible properties:

- `raw`: defaults to `false` - If set to `true`, values will ignore field and virtual setters
- `isNewRecord`: defaults to `false`
- `include`: an array of include options - Used to build prefetched/included model instances

*Used internally by `create`, `find`, `findAll` and more*

<a name="create" />
#### `create(Object values[, Object options])` {[EventEmitter](API-Reference-EventEmitter)} ####

[Builds](#build) a new model instance and calls [save](API-Reference-Instance#wiki-save) on it. `values` is passed to build and `options` is passed to save. EventEmitter `success` result will be the newly created instance.

<a name="findOne" />
#### `findOne(Object options)` {[EventEmitter](API-Reference-EventEmitter)} ####

`options` are described in detail in [Finders](API-Reference-Finders).

EventEmitter `success` result will be a single found model instance, or `null`.

<a name="findAll" />
#### `findAll([Object options])` {[EventEmitter](API-Reference-EventEmitter)} ####

`options` are described in detail in [Finders](API-Reference-Finders).

EventEmitter `success` result will be an `array` of found model instance, or an empty `array`.
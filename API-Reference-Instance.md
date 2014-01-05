- **Methods**
  - [set](API-Reference-Instance#wiki-set)
  - [get](API-Reference-Instance#wiki-get)
  - [changed](API-Reference-Instance#wiki-changed)
  - [previous](API-Reference-Instance#wiki-previous)
  - [toJSON](API-Reference-Instance#wiki-toJSON)
  - [save](API-Reference-Instance#wiki-save)
- **Properties**
  -  [values](API-Reference-Instance#wiki-values)

### Methods ###
<a name="set" />
#### `set(Object values [, Object options])` {void} ####
#### `set(String key, * value [, Object options])` {void} ####

Builds a new model instance. `values` is an object of key value pairs, must be defined but can be empty. `options` in an object with the following possible properties:

- `raw`: defaults to `false` - If set to `true`, values will ignore field and virtual setters
- `isNewRecord`: defaults to `false`
- `include`: an array of include options - Used to build prefetched/included model instances
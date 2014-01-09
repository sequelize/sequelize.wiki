Finders (`findAll`, `find`, `count`) take a multitude of options:

```
Model.findOne({
  attributes: [
    // ...
  ],
  where: { 
    // ...
  },
  include: [
    // ...
  ],
  limit: // ...
  offset: // ...
  order: // ...
});
```

- [include](API-Reference-Finders#wiki-include)

<a name="include" />
#### `include` ####

If `values` is an object and `raw` is `true` and no includes are in the Instance options, `set` will set `dataValues` to `values`, or extend it if it exists. Else `values` will be looped and a recursive `set` will be kalled with `key` and `value` from the hash.
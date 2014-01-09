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

The `include` option takes an array of `include` objects. A `include` object can consist of:

- `model`: 
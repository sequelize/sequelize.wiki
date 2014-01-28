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

Not that all options might not work with all finders. I.e. `attributes` does not work with `count`.

- [attributes](API-Reference-Finders#wiki-attributes)
- [where](API-Reference-Finders#wiki-where)
- [order](API-Reference-Finders#wiki-order)
- [limit](API-Reference-Finders#wiki-limit)
- [offset](API-Reference-Finders#wiki-offset)
- [include](API-Reference-Finders#wiki-include) *Eager loading / prefetching*

<a name="include" />
#### `include` ####

The `include` option takes an array of `include` objects. A `include` object can consist of:

- `model`: Indicated what model to include *Required*
- `as`: Indicates what alias to use, required if association was created with an alias.
- `include`: An array of nested `include` objects.
- `where`: An object of [`where`](API-Reference-Finders#wiki-where) conditions - Will be added to the ON clause of the join
- `required`: `true` by default if `where` is provided, else `false` - Will create a `INNER JOIN` instead of a `LEFT JOIN` if `true`

The association to include is based on the `model` and `as` option provided. Make sure they match your defined associations.

```
include: [
  {model: Post, include: [
    {model: Comment, where: {
      date: {gt: new Date(2012, 01, 01)}
    }}
  ]}
]
```
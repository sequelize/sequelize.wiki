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
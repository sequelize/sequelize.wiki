### [Promises](https://github.com/petkaantonov/bluebird#what-are-promises-and-why-should-i-use-them) replaces EventEmitter
1.7.0 and Sequelize originally used a custom event emitter to handle the return of results. This is where `done`, `success` and `error` comes from. We have now switched to promises internally and are returning promises from all calls. `done`, etc are deprecated but still supported for the time being.

#### Methods returning multiple arguments
Since we have switched to promises you will need to use `.spread()` for methods that return multiple argument, this includes, but is not limited to: `findOrCreate`, `findOrInitialize`, `update`

### [inflection](https://github.com/dreamerslab/node.inflection) replaces lingo, and changes to naming conventions
Lingo has been abbandoned for the last ½ year, and in addition there have been several long-standing bugs about weird pluralization. As a result, we are replacing it with the more popular and well maintained node.inflection library. In addition, we are also providing users a way to override the way model names are pluralized and singularized.

We are also changing how model names are aliasses are used in associations, making them more verbatim and, hopefully, more predictable. From now on, sequelize will only change the capitialiation of your model names in one case, and that is when creating association functions (such as `getTasks`, `addTask` etc.). We have chosen to keep this capitalization to make function names consistent with the camelcase function names used in the rest of the project.

In all other cases, the model name will not be changed.

##### Examples, comments show the difference between 1.7 and 2.0 behaviour:
```js
var User = sequelize.define('User', {}), Task = sequelize.define('Task', {});

User.hasMany(Task);
Task.belongsTo(User);

User.find().then(function (user) {
  user.getTasks() // no change
});
User.find({ include: [Task]}).then(function (user) {
  user.Tasks // first letter now upper cased
});
```

```js
var User = sequelize.define('user', {}), Task = sequelize.define('task', {});

User.hasMany(Task);
Task.belongsTo(User);

User.find().then(function (user) {
  user.getTasks() // no change
});
User.find({ include: [Task]}).then(function (user) {
  user.tasks // no change
});
```

```js
var User = sequelize.define('user', {}), Task = sequelize.define('task', {});

User.hasMany(Task, {as: 'PROJECTS'});
Task.belongsTo(User);

User.find().then(function (user) {
  user.getPROJECTS() // no change
});
User.find({ include: [{model: Task, as: 'PROJECTS'}]}).then(function (user) {
  user.PROJECTS // first letter is no longer lower cased
});
```

```js
var User = sequelize.define('user', {}), Task = sequelize.define('task', {});

User.hasMany(Task, {as: 'my_tasks'});
Task.belongsTo(User);

User.find().then(function (user) {
  user.getMy_tasks() // only first letter upper cased, underscoreds no longer changed to camel case
});
User.find({ include: [{model: Task, as: 'my_tasks'}]}).then(function (user) {
  user.my_tasks // no change
});
```

#### How do i mitigate this?
There are a couple of options. By far the easiest would by to change the name of all your models and relations to lower case - that will keep all the names the same. If, for some reason you don't want to change the name of your models or associations, you will have to go through all the places in your app where the model is used in eager loading and make sure that the name is correct.

### findOrCreate takes two arguments instead of three
`findOrCreate` now takes an object with a required where property, in order to make it look more like the rest of the api

__Old__
```js
Model.findOrCreate(where, defaults, options);
```

__New__
```js
Model.findOrCreate({ where: where, defaults: defaults}, options);
```

### Where arguments in bulk update and delete should be wrapped in an object

__Old__
```js
Model.update({ attrName: newValue }, { id: [1,2,3,4,5] })
Model.destroy({ id: [1,2,3,4,5] })
```

__New__
```js
Model.update({ attrName: newValue }, { where: { id: [1,2,3,4,5] } })
Model.destroy({ where: { id: [1,2,3,4,5] }})
```

### Backwards compatability changes between 2.0 and 1.7
- Sequelize now returns promises instead of its custom event emitter from most calls. This affects methods that return multiple values (like `findOrCreate` or `findOrInitialize`). If your current callbacks do not accept the 2nd success parameter you might be seeing an array as the first param. Either use `.spread()` for these methods or add another argument to your callback: `.success(instance)` -> `.success(instance, created)`.
- `.success()`/`.done()` and any other non promise methods are now deprecated (we will keep the codebase around for a few versions though). on('sql') persists for debugging purposes.
- Model association calls (belongsTo/hasOne/hasMany) are no longer chainable. (this is to support being able to pass association references to include rather than model/as combinations)
- `QueryInterface` no longer emits global events. This means you can no longer do things like `QueryInterface.on('showAllSchemas', function ... `
- `sequelize.showAllSchemas` now returns an array of schemas, instead of an array containinig an array of schemas
- `sequelize.transaction()` now returns a promise rather than a instance of Sequelize.Transaction
- `bulkCreate`, `bulkUpdate` and `bulkDestroy` (and aliases) now take both a `hooks` and an `individualHooks` option, `hooks` defines whether or not to run the main hooks, and `individualHooks` defines whether to run hooks for each instance affected.
- It is no longer possible to disable pooling, disable pooling will just result in a 1/1 pool.
- The `notNull` validator has been removed, use the Schema's `allowNull` property.
- All Validation errors now return a sequelize.ValidationError which inherits from Error.
- selectedValues has been removed for performance reasons, if you depend on this, please open an issue and we will help you work around it.
- foreign keys will now correctly be based on the alias of the model
  - if you have any 1:1 relations where both sides use an alias, you'll need to set the foreign key, or they'll each use a different foreign key based on their alias.
- foreign keys for non-id primary keys will now be named for the foreign key, i.e. pub_name rather than pub_id
  - if you have non-id primary keys you should go through your associations and set the foreignKey option if relying on a incorrect _id foreign key
- syncOnAssocation has been removed. It only worked for n:m, and having a synchronous function (hasMany) that invokes an asynchronous function (sync) without returning an emitter does not make a lot of sense. If you (implicitly) depended on this feature, sequelize.sync is your friend. If you do not want to do a full sync, use custom through models for n:m (`M1.hasMany(M2, { through: M3})`) and sync the through model explicitly.
- Join tables will be no longer be paranoid (have a deletedAt timestamp added), even though other models are.
- All tables in select queries will now be aliased with the model names to be support schemas. This will affect people stuff like `where: {'table.attribute': value}
- Raw queries are not nested by default, we now have to use the `nest` option.
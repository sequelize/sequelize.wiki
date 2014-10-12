* Move migration code from core to migration project
* Keep SQL generation in the core
* Discuss: Should we stay with `SequelizeMeta` respectively `sequelize_meta`?

## Changing the meta table's schema

### Current structure

* id (auto increment, primary key)
* from (varchar, refers to the state before the migration run)
* to (varchar, refers to the executed migration)

### Proposed structure

* name (varchar, primary key, not null, represents the name of the executed migration)

Having this change in place, it will be way easier to run migrations up and down.

## Structure of a migration

The migration's structure were pretty much the same as most (if not all) Ruby ORMs are doing it. There is an `up` method for running/executing a migration and a `down` method for reverting the migration. What ActiveRecord and Sequel (and eventually others) came up with in addition, is the method `change` which describes the `up` way of migrations. When reverting the migration it will actually just do the very opposite of what has been described. `create` becomes `drop`, etc.

Besides that I wonder if it makes sense to change the function's signature:

### Current signature

```js
module.exports = {
  up: function(migration, DataTypes, done) {
    // logic for transforming into the new state
    done() // sets the migration as finished
  },
 
  down: function(migration, DataTypes, done) {
    // logic for reverting the changes
    done() // sets the migration as finished
  }
}
```

* migration: An object which contains all the helpers methods for creating, dropping, modifying tables.
* DataTypes: An object with the known data types.
* done:      A callback function, which needs to be called once everything is done.

### Proposed signature

* As we are migrating everything to promises I think that we can remove the callback.
* `DataTypes` is also very questionable:
  * a) It would make much more sense to actually pass the `Sequelize` package, which contains the DataTypes
  * b) If we pass the `Sequelize` package, we could also just remove it and let the migration author use `var Sequelize = require("sequelize");`
* Question: We could eventually get remove the first argument as well and bind the methods to the function's scope.

**Current**

```js
module.exports = {
  up: function(migration, DataTypes, done) {
    migration.removeColumn('nameOfTheExistingTable', 'attr').success(function () {
      migration.addColumn(
        'nameOfAnExistingTable', 'nameOfTheNewAttribute', DataTypes.STRING
      ).done(done);
    });
  }
};
```

**Proposal #1**

```js
var Sequelize = require('sequelize');

module.exports = {
  up: function () {
    return this
      .removeColumn('nameOfTheExistingTable', 'attr')
      .then(function () {
        return this.addColumn(
          'nameOfAnExistingTable', 'nameOfTheNewAttribute', Sequelize.STRING
        );
      });
  }
};
```

**Proposal #2**

```js
var Sequelize = require('sequelize');

module.exports = {
  up: function (migrator) {
    return migrator
      .removeColumn('nameOfTheExistingTable', 'attr')
      .then(function () {
        return migrator.addColumn(
          'nameOfAnExistingTable', 'nameOfTheNewAttribute', Sequelize.STRING
        );
      });
  }
};
```

**Proposal #3 (using `with`)**

```js
var Sequelize = require('sequelize');

module.exports = {
  up: function () {
    return removeColumn('nameOfTheExistingTable', 'attr')
      .then(function () {
        return addColumn(
          'nameOfAnExistingTable', 'nameOfTheNewAttribute', Sequelize.STRING
        );
      });
  }
};
```

### Backwards compatibility

In order to not break the current migrations, we can just call the functions with:

```js
up(migration, Sequelize, callback)
```
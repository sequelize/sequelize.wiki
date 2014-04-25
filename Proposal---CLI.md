Plan:

- Remove the current `bin/sequelize` of the `sequelize` repository.
- Create a new repository called `sequelize-cli`.
- Transfer the logic and the tests of the previous cli.
- Discuss: Add `sequelize-cli` as a dependency to `sequelize`. sdepold's opinion: nope!
- Add `sequelize` as a dependency to `sequelize-cli`.
- Rework `sequelize-cli` to use gulp.

The upcoming CLI schema:

- The new default will be `sequelize help`. Currently its just crap.
- `sequelize -h/--help` => `sequelize h(elp)`
- `sequelize -V/--version` => `sequelize v(ersion)`
- `sequelize -i/--init` => `sequelize init`
- `sequelize -i -f` => `sequelize init:force`
- `sequelize -m/--migrate` => `sequelize migrate`
- `sequelize -m -u` => `sequelize migrate:undo`
- `sequelize -e / --env <env>` => `NODE_ENV=<env> sequelize`
- `sequelize -c / --create-migration <name>` => `sequelize g(enerate) m(igration) <name>` or `sequelize generate:migration <name>`
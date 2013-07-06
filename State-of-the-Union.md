Just a general todo list for [sequelizejs](https://github.com/sequelize/sequelize) in no particular order whatsoever. Feel free to comment on any of these issues or submit a pull request. I'm usually pretty busy, but every now and then I usually don't mind upgrading the tools I use everyday. Any kind of contribution is welcomed.

# Doc Changes

- [x] Write about the new scope functionality
- [ ] https://github.com/sequelize/sequelize/pull/716 - write about eagerloading/saving
- [ ] https://github.com/sequelize/sequelize/pull/728 - explicit migrations
- [ ] https://github.com/sequelize/sequelize/pull/698 -M2M custom table names
- [x] https://github.com/sequelize/sequelize/pull/743
- [ ] QueryOptions
- [ ] https://github.com/sequelize/sequelize/pull/626 - promises
- [x] https://github.com/sequelize/sequelize/pull/648 - make sure noted in doc...
- [ ] hstore
- [ ] https://github.com/sequelize/sequelize/pull/597/files - paranoid
- [x] https://github.com/sequelize/sequelize/pull/569 - bulks
- [ ] https://github.com/sequelize/sequelize/pull/567 up/down migrations
- [ ] https://github.com/sequelize/sequelize/pull/564 - schematic
- [x] https://github.com/sequelize/sequelize/pull/527/files - deleteAll??
- [ ] https://github.com/sequelize/sequelize/pull/525/files - filesFilter/migrations
- [x] https://github.com/sequelize/sequelize/pull/483 - reload
- [x] https://github.com/sequelize/sequelize/pull/477/files - array groups
- [ ] BIG: Write an entire manual for Sequelize (write about the internals, how everything works with each other, etc)

# General TODO

- [ ] multiple primary keys
- [ ] multiple unique keys
- [ ] multiple index keys (smart sorting on the where object too)
- [ ] https://github.com/sequelize/sequelize/pull/651#issuecomment-19383059 - bug?
- [ ] add "fake" hstore support for mysql/sqlite3
- [ ] add "fake" array support for mysql/sqlite3
- [ ] code clean up/sweep!
- [ ] method support
- [ ] https://github.com/sequelize/sequelize/pull/523 -- add buster test + docs
- [ ] https://github.com/sequelize/sequelize/pull/457 updates some fields only -- tests + docs
- [ ] migrations up/down/tests-up/tests-down
- [x] enable ENV for spec tests
- [ ] Add binary tests using bats or something similar.
- [ ] Add support for handling with arrays, enums, etc. within the smartWhere Object
- [ ] Migrate all tests to buster.js
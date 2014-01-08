_**This is a living document. As the codebase is updated, we hope to keep this document updated as well. Unless otherwise stated, this document currently applies to the latest Sequelize release**_

**Note:** This page serves as a reference. To learn step-by-step on how to use Sequelize, please refer to [Getting Started](http://sequelizejs.com/articles/getting-started).

- [Model/DAOFactory](API-Reference-Model)
  - **Methods**
    - [build](API-Reference-Model#wiki-build)
    - [create](API-Reference-Model#wiki-create)
    - [find](API-Reference-Model#wiki-find)
    - [findAll](API-Reference-Model#wiki-findAll)
- [Instance/DAO](API-Reference-Instance)
  - [.set(String key, * value[, Object options])](API-Reference-Instance#wiki-set)
  - [.set(Object values[, Object options])](API-Reference-Instance#wiki-set)
  - [.get(String key[, Object options])](API-Reference-Instance#wiki-get)
  - [.get([Object options])](API-Reference-Instance#wiki-get)
  - [.changed(String key)](API-Reference-Instance#wiki-changed)
  - [.previous(String key)](API-Reference-Instance#wiki-previous)
  - [.toJSON()](API-Reference-Instance#wiki-toJSON)
  - [.save(Object options)](API-Reference-Instance#wiki-save)
  - [.values](API-Reference-Instance#wiki-values)
  - [.Model](API-Reference-Instance#wiki-model)
- [Finders](API-Reference-Finders)
  - [Filtering](API-Reference-Finders#wiki-filtering)
  - [Ordering/sorting](API-Reference-Finders#wiki-ordering)
  - [Prefetching](API-Reference-Finders#wiki-prefetching) *(aka eager loading, including)* 
- [EventEmitter](API-Reference-EventEmitter)
  - [new EventEmitter([Function onRun])](API-Reference-EventEmitter#wiki-constructor)
  - [.run()](API-Reference-EventEmitter#wiki-run)
  - [.emit(String event[, * value, * value, ...])](API-Reference-EventEmitter#wiki-emit)
  - [.success(Function onSuccess)](API-Reference-EventEmitter#wiki-success)
  - [.error(Function onError)](API-Reference-EventEmitter#wiki-error)
  - [.done(Function onSuccess, Function onError)](API-Reference-EventEmitter#wiki-done)
  - [.then(Function onFulfilled, Function onRejected)](API-Reference-EventEmitter#wiki-then)
  - [.proxy(EventEmitter emitter[, Object options])](API-Reference-EventEmitter#wiki-proxy)
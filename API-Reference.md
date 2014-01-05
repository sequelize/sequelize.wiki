_**This is a living document. As the codebase is updated, we hope to keep this document updated as well. Unless otherwise stated, this document currently applies to the latest Sequelize release**_

**Note:** This page serves as a reference. To learn step-by-step on how to use Sequelize, please refer to [Getting Started](http://sequelizejs.com/articles/getting-started).

- [Model/DAOFactory](API-Reference-Model)
  - **Methods**
    - [build](API-Reference-Model#wiki-build)
    - [create](API-Reference-Model#wiki-create)
    - [find](API-Reference-Model#wiki-find)
    - [findAll](API-Reference-Model#wiki-findAll)
- [Instance/DAO](API-Reference-Instance)
  - **Methods**
    - [set](API-Reference-Instance#wiki-set)
    - [get](API-Reference-Instance#wiki-get)
    - [changed](API-Reference-Instance#wiki-changed)
    - [previous](API-Reference-Instance#wiki-previous)
    - [toJSON](API-Reference-Instance#wiki-toJSON)
    - [save](API-Reference-Instance#wiki-save)
  - **Properties**
    -  [values](API-Reference-Instance#wiki-values)
- [Finders](API-Reference-Finders)
  - [Filtering](API-Reference-Finders#wiki-filtering)
  - [Ordering/sorting](API-Reference-Finders#wiki-ordering)
  - [Prefetching](API-Reference-Finders#wiki-prefetching) *(aka eager loading, including)* 
- [EventEmitter](API-Reference-EventEmitter)
  - [new EventEmitter](API-Reference-EventEmitter#wiki-constructor)
  - **Methods**
    - [run](API-Reference-EventEmitter#wiki-run)
    - [emit](API-Reference-EventEmitter#wiki-emit)
    - [success](API-Reference-EventEmitter#wiki-success)
    - [error](API-Reference-EventEmitter#wiki-error)
    - [done](API-Reference-EventEmitter#wiki-done)
    - [then](API-Reference-EventEmitter#wiki-then)
    - [proxy](API-Reference-EventEmitter#wiki-proxy)
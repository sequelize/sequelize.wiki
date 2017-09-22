### Background

We assume you already have `node` and `npm` installed into your system. If you're not sure about that, you can run these commands in terminal:

```bash
node -v
# outputs like v6.2.0 , otherwise it will be an error

npm -v
# outputs like 3.8.9 , otherwise it will be an error
```

If not installed, you can get them from the following sources:

* Install single node version via [Nodejs.org](https://nodejs.org)
* (_Or my favorite_) Use [nvm](https://github.com/creationix/nvm) and use multiple `node` and `npm` versions at once.

### Installation

Next step is an easy one, just go to your project directory via terminal and run the following command:

```bash
npm install --save sequelize

# this installs sequelize to your project and saves it in your package.json as well
```

Now you will have to install a database package. Here is the list of all database and the package you will need:

| Dialect | Package |
| :---: |:---:|
| MySQL | mysql |
| Postgres | pg |
| SQLite | sqlite3 |
| MSSQL | tedious |

Say you want to use `sequelize` with a Postgres database. You will have to install `pg` package. 

```bash
npm install --save pg
```
You can connect to multiple databases, you just have to install the correct package as well :)
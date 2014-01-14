## WIP ##

```
mkdir -p lib/dialects/<dialect-name>
cp lib/dialects/abstract/* lib/dialects/<dialect-name>/
```

* Add <dialect-name> to `test/config/config.js`
* Add <dialect-name> to `Makefile`
* Extend your code until the following command is correctly running:

```
GREP="QueryInterface " make <dialect-name>
```

This will run all the tests for the `QueryInterface` scoped to your dialect. If this gets green, there is a fair chance that the rest of your code will just need small fixes to be spec compliant.
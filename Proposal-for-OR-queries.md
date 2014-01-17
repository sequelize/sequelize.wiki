### Basic version of OR queries:

```js
User.find({
  where: Sequelize.or({
    name: 'John Doe',
    size: 180
  }, {
    name: 'Jane Doe',
    size: 170
  })
})
```

Generates the following (MySQL) query:

```sql
SELECT * FROM Users WHERE ((name='John Doe' AND size=180) OR (name='Jane Doe' AND size=170)) LIMIT 1
```

### Nested OR query

#### Proposal #1

```js
User.find({
  where: Sequelize.and(
    {
      name: 'John Doe',
      size: 180
    },
    Sequelize.or({
      age: 18,
      hair_color: 'blue'
    })
  )
})
```

Generates the following (MySQL) query:

```sql
SELECT * FROM Users WHERE (name='John Doe' AND size=180 AND (age=18 OR hair_color='blue')) LIMIT 1
```

#### Proposal #2

```js
User.find({
  where: [
    {
      name: 'John Doe',
      size: 180
    },
    Sequelize.or({
      age: 18,
      hair_color: 'blue'
    })
  ]
})
```
Generates the following (MySQL) query:

```sql
SELECT * FROM Users WHERE (name='John Doe' AND size=180 AND (age=18 OR hair_color='blue')) LIMIT 1
```
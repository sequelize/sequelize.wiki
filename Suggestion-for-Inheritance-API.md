So here's the deal. I'd like to implement the inheritance functionality to sequelize models.

Those would be the main API add ons `extends` `virtual` and `super`
And be able to validate types with `type=AModel` (Maybe create new Sequelize.DataType when defining this)

`extends` would serve as indicating which type is the model's "supermodel"
`virtual` would just be a parameter indicating that this model cannot be instantiate
`super` would be called from a class method or instance method and access the superclass overridden method(?)

Would also be nice to be able to redefine association rules, like 
```
Animal = sequelize.define('Animal', {})
Cat = sequelize.define('Cat', {})
Dog = sequelize.define('Dog', {})

Cat.extends(Animal)
Dog.extends(Animal)

Person = sequelize.define('Person',{})
GrandMa = sequelize.define('GrandMa', {})
GrandMa.extends(Person)

Person.hasMany(Animals, {as : 'pets'}) //Person type can have any type of animal as pets
Grandma.hasMany(Cats, {as : 'pets'}) //GrandMa type can only haz cats as pets

GrandMa.getPets() //Would return all GrandMa's pets
Dog.create().complete(function(err, dog){
  GrandMa.addPet(dog).complete(function(err){ //Throws an error. Grandma can only have cats!
  })
})


```


```
var Feline = sequelize.define('Feline', {}, {virtual : true})
var Cat= sequelize.define('Cat', {})
var Lion = sequelize.define('Lion', {})

Cat.extends(Feline)
Lion.extends(Cat)

var FelineFood = sequelize.define('AnimalFood', {for : Feline},{virtual : true})
var CatFood = sequelize.define('CatFood', {name : sequelize.STRING, for : Cat})
var LionFood = sequelize.define('LionFood')

var GarfieldFood = sequelize.define('CatFood', {
  for : { //Possible to redefine a field's validation properties without creating a new column
    validate : function(instance){
      if (instance.name !== 'Garfield') { //Can access instance attributes
        raise ("This ain't for Garfield") 
        super()
} } } }
```

Let's take a use case : 

```
var Animal = sequelize.define(Animal, { paws : sequelize.INTEGER, name : sequelize.STRING })
var Reptile = sequelize.define(Reptile, { eggs : sequelize.INTEGER })
var Mammal = sequelize.define(Mammal, { mammae : sequelize.INTEGER }, {virtual : true})

Reptile.extends(Animal)
Mammal.extends(Animal)

var gekko = Reptile.create({ name : 'gekko', paws : 4, eggs : 2}).complete(function(err, reptile){ }) 
// would create an animal and a reptile entry in the database

Reptile.findAll({where : {paws : 4}})
// would return all reptiles which are animals with 4 paws

Reptile.extends(Mammal)
// would return an error

var animal = Animal.create({ paws : 3 })
// would return an error because it is not allowed to instantiate a virtual class

```

Basically, this feature would mimic the class-based inheritance hierarchy. I think it would be useful to create complex data structures.


Let's take another more complex example
```
// Parties models
// Parties
var Party = sequelize.define('Party', {}, {virtual : true})

// A person..
var Person = sequelize.define('Person', {firstname : sequelize.STRING, lastname : sequelize.STRING})

// An organization..
var Organization = sequelize.define('Organization, {name : sequelize.STRING})

// A position (job) available or not
var Position = sequelize.define('Position',{description : sequelize.STRING})


// Person, Position and Organization are parties
Person.extends(Party)
Organization.extends(Party)
Position.extends(Party)

// Organizations can be hierarchical
Party.hasOne(Party, {as : 'Parent'})



// Relationship Models
// Relationships
var Relation = sequelize.define('Relation' { begin : sequelize.DATE, end : sequelize.DATE }, {virtual : true})

// Responsibility relationship
var Responsibility = sequelize.define('Responsibility', {})

// Authorization relationship
var Authorization = sequelize.define('Authorization', {accessLevel : sequelize.INTEGER})

// Family relationship
var Family = sequelize.define('Family', {accessLevel : sequelize.INTEGER})

// Responsibility and Authorization are relationships
Responsibility.extends(Relation)
Authorization.extends(Relation)
Family.extends(Relation)

// A relation identifies a source party with a target party
Relation.hasOne(Party, {as : 'Source'})
Relation.hasOne(Party, {as : 'Target})



//Locator Models
//Locators is used to represent an address, phone number, etc. identifying a person's mean of communication
var Locator = sequelize.define('Locator', { })

//The party being identifier (organization, person, position)
Locator.hasOne(Party, { as : 'Located'}) 

//Plain telephone number
var TelephoneLocator = sequelize.define('TelephoneLocator', { number : sequelize.STRING }) 
TelephoneLocator.extends(Locator)

//The extension of a telephone number. E.g. office / post number
var ExtensionLocator = sequelize.define('ExtensionLocator', { extension : sequelize.INTEGER })
ExtensionLocator.extends(Locator)

//An ExtensionLocator identifies a Party, but is dependent on a base telephone number. 
// Does not subclass it but instead is linked to it
ExtensionLocator.hasOne(TelephoneLocator, {as : 'LocatedPhone'}) 




var john, acme, securityGuard, job, phone, extension, auth, cellNumber;

// John is a nice man
Person.create({firstName : 'John', lastName : 'Doe'}).complete(function(err, person){
   john = person
})

// Acme is a company in his town
Organization.create({name : 'Acme'}).complete(function(err, organization){
   acme = organization
})

//This is their phone number
TelephoneLocator.create({located : acme, number : '872-394-1834'}).complete(function(err, telLocator)){
  phone = telLocator;
}

// It hires a security guard
Position.create({parent : acme, description : 'Security Guard'}).complete(function(err, position){
  securityGuard = position
})

// That can open funky doors
Authorization.create({source : acme, target : securityGuard, accessLevel : 101}).complete(function(err, anAuth){
  auth = anAuth;
})

// You can reach him at this extension number
ExtensionLocator.create({located : securityGuard, locatedPhone : phone, extension : '911'}).complete(function(err, anExtension){
  extension = anExtension 
})

// John works as a security guard 
Responsibility.create({source : john, target : securityGuard, begin : now(), end : null})
.complete(function(err, responsibility){
  job = responsibility
})

//Also has a cellphone for lonely nights
TelephoneLocator.create({located : john, number : '222-143-1234'}).complete(function(err, cellNumber)){
  cellNumber = telLocator;
}

// (Let's say this method is in the instance methods)
Person.quits = function(instance){
   Responsibility.find(where : {source : instance}).complete(err, responsibility){
     responsibility.setEndDate(now()).complete(function(err){
       return 'Free time!';
     })
   })
}

// John doesn't like his job
john.quits();

// Finds another one...
var anotherJob
Responsibility.create({source: john, target : anotherJob}).complete(function(err, resp){
  anotherJob = resp
})



// This is helen
Person.create({firstName : 'Hellen', lastName: 'Altfest'}).complete(function(err, person){
sister = person;
})

// His sister
var family // (family relationship)
Family.create({source : john, target: sister}).complete(function(err, relation){
 family = relation 
})

// Let's see john's relations
Relation.findAll(where : {source : john}).complete(function(err, relations){
   console.log(relations)
   // Outputs a hash with type as key
   // Responsibilities : 
   //     [0] job
   //     [1] anotherJob
   // Family
   //     [0] sister
})

// Helen's relations
   // Outputs a hash with type as key
   // Family
   //     [0] sister

Let's define a BigResponsibility
BigResponsibility = sequelize.define('BigResponsibility', {})
BigResponsibility.extends(Responsibility)

var bigResponsibility
BigResponsibility.create({source : john, target : acme}).complete(function(err, bigResp){
  bigResponsibility = bigResp;
})

// Johns relations
   // Outputs a hash with type as key
   // Responsibilities : 
   //     [0] job
   //     [1] anotherJob
   // BigResponsibilities
   //     [0] bigResponsibility
   // Family
   //     [0] sister

Person.findAll({where : {name : 'john'}, {hierarchical : true}})
// Option to have hierarchical structure
// Johns relations
   // Outputs a hash with type as key
   // Relations : 
   //   Children : 
   //     Responsibilities :
   //       Children : 
   //         BigResponsibilities : 
   //           [0] : bigResponsibility
   //       Data :  
   //         [0] job
   //         [1] anotherJob
   //     Family
   //       Data : 
   //         [0] sister

Person.findAll({where : {name : 'john'}, {serial : true}})
// Option to have hierarchical structure
// Johns relations
   // [0] job
   // [1] sister
   // [2] anotherJob
   // [3] bigResponsibility

Person.find({where : {name : 'john', type : {model : responsibility, includeDescendants : true }}} //Default
// Johns relations
   // Outputs a hash with type as key
   // Responsibilities : 
   //     [0] job
   //     [1] anotherJob
   // BigResponsibilities
   //     [0] bigResponsibility

Person.find({where : {name : 'john', type : {model : Responsibility, includeDescendants : false }}}
// Johns relations
   // Outputs a hash with type as key
   // Responsibilities : 
   //     [0] job
   //     [1] anotherJob

// Easy validation of subtypes
var Responsibility = sequelize.define('Responsibility', { 

   // do not add another field as 'source' exists already a parent class
   source : {
      validate : {
         type : Person
      }
   }
   // same here, do not add another field as it already exists.
   target : {
      type : sequelize.INTEGER // error when trying to redefine overridden field type
      validate : {
         type : [Organization, Position]
      }
   } 
})
```

And more to come
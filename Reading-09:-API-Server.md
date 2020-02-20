#### Express: Router Parameters
* Usually if we have a parameter in our route, our middleware will have to run on every request with that route.
* Instead, you can set your middleware to run only when certain parameters are present.

#### Sub Documents in Mongoose
* Allows us to take our schemas a step further and describe a deeper part of a data model.
* You can nest models within models. It looks something like the following:
```javascript

const childSchema = new Schema({ name: 'string' });
const house = new Schema({ address: 'string', city: 'string', state: 'string' });

const adult = new Schema({
  // Array of subdocuments
  children: [childSchema],

  // Single nested subdocuments.
  address: house
});
```

#### Joining Data/Documents in Mongo
* NoSQL databases don't really join.  Doing so is considered an anti-pattern.
* ```populate()``` is a method in Mongoose that connects 2 collections.
* There are 2 methods of doing this:
   1. Physically joining using a reference to another colleciton
   2.  Virtual Population. You create a virtual field in a document that points to a field in another document. 
* Pre and Post hooks (middleware)
- You can inject logic at various points of a data record.  Things like validation.

* Direct Population (References)
  - You can do this by creating a reference column in the collection and then, when you save, you push() into the reference field with the _id of the referenced document.


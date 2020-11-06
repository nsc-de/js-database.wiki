## Quickstart files

_Start your project faster by using a template_

We've prepared some templates for you to make your start as easy and fast as possible. You can find the quickstart templates [here](https://github.com/nsc-de/js-database/wiki/Templates#default-quick-start).

## Quickstart Tutorial

### Basic Quickstart

Import using Typescript
```ts
import { createDatabase } from 'nscdb';
import { JsonFileAdapter } from 'nscdb/json_adapter';
```

Import using Javascript

```js
const { createDatabase } = require('nscdb');
const { JsonFileAdapter } = require('nscdb/json_adapter');
```

A basic Quickstart using Json

```js
let database = await createDatabase(new JsonFileAdapter("./database.json"));

// Set defaults
database.setDefaults({
  users: []
});

// Push a value into the Database
let users = database.get("users");
users.push({
  id: database.generateId("users"),
  name: 'Harleen Dolan',
  password: 'a password'
});
  
users.push({
  id: database.generateId("users"),
  name: 'Lisa Bradley',
  password: 'another password'
});

// print output data from the database
console.log(database.data);

// Console Output:
// >> {
// >>   users: [
// >>     { id: 0, name: 'Harleen Dolan', password: 'a password' },
// >>     { id: 1, name: 'Lisa Bradley', password: 'another password' }
// >>   ],
// >>   id_counters: { users: 1 }
// >> }

// Save the Database
await database.saveData();
```

### Continue after Quickstart
_Have a look at these follow-up-guides_
* [Synchronous Usage (instead of the Async usage)](https://github.com/nsc-de/js-database/wiki/Synchronous-usage)
* [Using Yaml (instead of json)](https://github.com/nsc-de/js-database/wiki/Using-Yaml)
* [Using XML (instead of json)](https://github.com/nsc-de/js-database/wiki/Using-XML)
# Node Quickstart

_Start your project faster by using a template_

## Quickstart files

| Async | Typescript                                                                                                 | Javascript                                                                                                 |
|-------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| Json  | [Typescript Json](https://github.com/nsc-de/js-database/blob/master/example/typescript/quickstart.ts)      | [Javascript Json](https://github.com/nsc-de/js-database/blob/master/example/javascript/quickstart.js)      |
| Yaml  | [Typescript Yaml](https://github.com/nsc-de/js-database/blob/master/example/typescript/yaml-quickstart.ts) | [Javascript Yaml](https://github.com/nsc-de/js-database/blob/master/example/javascript/yaml-quickstart.js) |

| Sync | Typescript                                                                                                      | Javascript                                                                                                      |
|------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Json | [Typescript Json](https://github.com/nsc-de/js-database/blob/master/example/typescript/quickstart-sync.ts)      | [Javascript Json](https://github.com/nsc-de/js-database/blob/master/example/javascript/quickstart-sync.js)      |
| Yaml | [Typescript Yaml](https://github.com/nsc-de/js-database/blob/master/example/typescript/yaml-quickstart-sync.ts) | [Javascript Yaml](https://github.com/nsc-de/js-database/blob/master/example/javascript/yaml-quickstart-sync.js) |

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

### Yaml

If you want to use yaml instead, replace the json adapter with a yaml adapter and install `js-yaml` api
<br><br>
install `js-yaml` using npm
```sh
npm i js-yaml
```
Import using Typescript
```ts
import { YamlFileAdapter } from 'nscdb/yaml_adapter';
```
Import using Javascript
```js
const { YamlFileAdapter } = require('nscdb/yaml_adapter');
```
Database creation
```js
let database = await createDatabase(new JsonFileAdapter("./database.json"));
```

### Synchronous usage
_**Warning:** Using synchronus versions of some adapters may slow down you application._

First of all use the synchronous adapters of the adapter
<br><br>
Typescript
```ts
import { createDatabase } from 'nscdb';
import { SyncJsonFileAdapter } from 'nscdb/json_adapter';
```
Javascript
```js
const { createDatabase } = require('nscdb');
const { SyncJsonFileAdapter } = require('nscdb/json_adapter');
```
Now you can use the normal quickstart, but no await is needed anymore
```js
let database = createDatabase(new JsonFileAdapter("./database.json"));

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
database.saveData();
```
If you want to use yaml instead of json, it's quite simple. You just need to replace the json-adapter with a yaml-adapter and install the `js-yaml` api
<br><br>

## General

### Installing `js-yaml`
install `js-yaml` using npm
```sh
npm i js-yaml
```
install `js-yaml` using yarn
```sh
yarn add nscdb
```

## Async Yaml Adapter
### Importing

(You can remove the import of the json adapter and replace it with this one)

Import using Typescript
```ts
import { YamlFileAdapter } from 'nscdb/yaml_adapter';
```
Import using Javascript
```js
const { YamlFileAdapter } = require('nscdb/yaml_adapter');
```

### Database Creation
When creating a database you have to use the YamlFileAdapter instead of the JsonFileAdapter.
```js
let database = await createDatabase(new YamlFileAdapter ("./database.yml"));
```
From here it is the same as with the json adapter. The database should act exactly the same.


## Sync Yaml Adapter
### Importing

(You can remove the import of the json adapter and replace it with this one)

Import using Typescript
```ts
import { SyncYamlFileAdapter } from 'nscdb/yaml_adapter';
```
Import using Javascript
```js
const { SyncYamlFileAdapter } = require('nscdb/yaml_adapter');
```

### Database Creation
When creating a database you have to use the SyncYamlFileAdapter instead of the SyncJsonFileAdapter.
```js
let database = createDatabase(new SyncYamlFileAdapter ("./database.yml"));
```
From here it is the same as with the json adapter. The database should act exactly the same.
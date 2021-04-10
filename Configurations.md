# User applied Configuration

  **Configs:** Configuration that is used for the creating desired project.This configuration is applied by the end user through CLI.The name of the config file is decided by the user , as user creates the file and apply it using **readyGo** CLI.

- The documentation convers sample configurations for **http & grpc** services.

- The below is the simple **json configuration for http & mongo** project.

``` json
{
  "version": "0.1",
  "kind": "http",
  "project": "mongo_sample",
  "databaseSpec": {
    "kind": "mongo",
    "connectionString": "mongodb://localhost:27017",
    "name": "sample"
  },
  "apiSpec": {
    "kind": "http",
    "port": "8082",
    "version": "v1"
  },
  "models": [
      {
        "name": "product",
        "fields": [
          {
            "name": "name",
            "type": "string",
            "isKey": true
          },
          {
            "name": "description",
            "type": "string",
            "validateExp": "[a-zA-Z0-9]"
          },
          {
            "name": "refNos",
            "type": "[]long"
          },
          {
            "name": "hasStock",
            "type": "bool"
          },
          {
            "name": "status",
            "type": "string"
          },
          {
            "name": "lastModified",
            "type": "string"
          }
        ]
      }
    ]
}
```
### The below is the simple yaml configuration for http | mongo project


``` yaml
---
version: '0.1'
kind: http
project: mongo_sample
databaseSpec:
  kind: mongo
  connectionString: mongodb://localhost:27017
  name: sample
apiSpec:
  kind: http
  port: '8082'
  version: v1
models:
- name: product
  fields:
  - name: name
    type: string
    isKey: true
  - name: description
    type: string
    validateExp: "[a-zA-Z0-9]"
  - name: refNo
    type: long
  - name: hasStock
    type: bool
  - name: status
    type: string
  - name: lastModified
    type: string

```

### The below is the simple json configuration for http | sql project

``` json
{
  "version": "0.1",
  "kind": "http",
  "project": "sql_sample",
  "databaseSpec": {
    "kind": "sql",
    "connectionString": "user=jiten  password=admin host=localhost port=5432 dbname=sample",
    "name": "sample"
  },
  "apiSpec": {
    "kind": "http",
    "port": "8083",
    "version": "v1"
  },
  "models": [
      {
        "name": "product",
        "fields": [
          {
            "name": "name",
            "type": "string",
            "isKey": true
          },
          {
            "name": "description",
            "type": "string",
            "validateExp": "[a-zA-Z0-9]"
          },
          {
            "name": "refNo",
            "type": "long"
          },
          {
            "name": "hasStock",
            "type": "bool"
          },
          {
            "name": "status",
            "type": "string"
          },
          {
            "name": "lastModified",
            "type": "string"
          }
        ]
      }
    ]
}
```

### The below is the simple yaml configuration for http | sql project

``` yaml
---
version: '0.1'
kind: http
project: sql_sample
databaseSpec:
  kind: sql
  connectionString: user=jiten  password=admin host=localhost port=5432 dbname=sample
  name: sample
apiSpec:
  kind: http
  port: '8083'
  version: v1
models:
- name: product
  fields:
  - name: name
    type: string
    isKey: true
  - name: description
    type: string
    validateExp: "[a-zA-Z0-9]"
  - name: refNo
    type: long
  - name: hasStock
    type: bool
  - name: status
    type: string
  - name: lastModified
    type: string

```

### The below is the simple json configuration for grpc | mongo project

``` json
{
    "version": "0.1",
    "kind": "grpc",
    "project": "productsample",
    "databaseSpec": {
      "kind": "mongo",
      "connectionString": "mongodb://localhost:27017",
      "name": "sample"
    },
    "apiSpec": {
      "kind": "grpc",
      "port": "50057",
      "version": "v1"
    },
    "models": [
      {
        "name": "product",
        "fields": [
          {
            "name": "name",
            "type": "string",
            "isKey": true
          },
          {
            "name": "description",
            "type": "string",
            "validateExp": "[a-zA-Z0-9]"
          },
          {
            "name": "refNo",
            "type": "long"
          },
          {
            "name": "hasStock",
            "type": "bool"
          },
          {
            "name": "status",
            "type": "string"
          },
          {
            "name": "lastModified",
            "type": "string"
          }
        ]
      }
    ]
  }
```
### The below is the simple yaml configuration for grpc | mongo project

``` yaml
---
version: '0.1'
kind: grpc
project: productsample
databaseSpec:
  kind: mongo
  connectionString: mongodb://localhost:27017
  name: sample
apiSpec:
  kind: grpc
  port: '50057'
  version: v1
models:
- name: product
  fields:
  - name: name
    type: string
    isKey: true
  - name: description
    type: string
    validateExp: "[a-zA-Z0-9]"
  - name: refNo
    type: long
  - name: hasStock
    type: bool
  - name: status
    type: string
  - name: lastModified
    type: string
```

### The below is the simple json configuration for grpc | mongo project

``` json
{
  "version": "0.1",
  "kind": "grpc",
  "project": "sql_sample",
  "databaseSpec": {
    "kind": "sql",
    "connectionString": "user=jiten  password=admin host=localhost port=5432 dbname=sample",
    "name": "sample"
  },
  "apiSpec": {
    "kind": "grpc",
    "port": "8083",
    "version": "v1"
  },
    "models": [
      {
        "name": "product",
        "fields": [
          {
            "name": "name",
            "type": "string",
            "isKey": true
          },
          {
            "name": "description",
            "type": "string",
            "validateExp": "[a-zA-Z0-9]"
          },
          {
            "name": "refNo",
            "type": "long"
          },
          {
            "name": "hasStock",
            "type": "bool"
          },
          {
            "name": "status",
            "type": "string"
          },
          {
            "name": "lastModified",
            "type": "string"
          }
        ]
      }
    ]
  }
```
### The below is the simple yaml configuration for grpc | mongo project

``` yaml
---
version: '0.1'
kind: grpc
project: sql_sample
databaseSpec:
  kind: sql
  connectionString: user=jiten  password=admin host=localhost port=5432 dbname=sample
  name: sample
apiSpec:
  kind: grpc
  port: '8083'
  version: v1
models:
- name: product
  fields:
  - name: name
    type: string
    isKey: true
  - name: description
    type: string
    validateExp: "[a-zA-Z0-9]"
  - name: refNo
    type: long
  - name: hasStock
    type: bool
  - name: status
    type: string
  - name: lastModified
    type: string
```

_json to yaml conversion online. The credit goes to https://www.json2yaml.com/_

- Even though "version" is given in the above json and yaml file, as of now there is no schema validation against any versions of the file.

- kind: This is to define, what kind of output project that this configuration is for. Example http | grpc | cloudEvent etc.

- project: The name of the output project.

- databaseSpec: This specs is to define database related specs. Like database connection information and name of the database.

- apiSpec: This specs is to define http | grpc | cloudEvent specs. If http what is the port that it has to use , what is the api version that has to be maintained etc.

- models: This is to define all models that are going to be used in the project. Model is a key component in this project as based on model the who project is designed. You can create as many models as required.

  - name: Name of the model. It should be a valid GoLang identifier. If not the linter returns the error during generation. The first letter is automatically taken as upper-case even it is defined in lower-case.

  - fields: This is to define all fields for model.

    - name: Name of the filed in the model.It must be a valid go identifier.If not the linter returns the error during generation. The first letter is automatically taken as upper-case even it is defined in lower-case.
    
    - type: Type of the field. Currently it supports only go primitive types. string, int , float32 etc.

    - isKey: This is to define whether this particular field is a key field. That means while generating database methods, **readyGo* creates a special method so that this any record with this field cannot be re-created or updated. Ensures to maintain unique record. User can create as many isKey=true fields as required.

    - validateExp: This is to add in the Validation logic for this model.User has to give respective regular expression in order it to validate. RegEx must be go specific.


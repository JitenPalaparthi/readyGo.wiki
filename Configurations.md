# Configuration Samples

- There are **two kinds of configurations** in **readyGo** project.

    1. **Configs:** Configuration file that has to be applied to generate applications using readyGo cli.

    2. **Mappings:** Configuration that is used for the pipeline mappings for each specific type of the project.This configuration is used by the template developer, currently the developers developing readyGo project.The name of the file is mappings.json. This will not be applied but developer can change it according to file generation requirements.Changing of mappings happen in rare cases as and when developer has a special requirement in their project.

- readyGo supports **json** and **yaml** configurations.

- Here is the simple **json configuration for http & mongo** project for 1st kind of configuration.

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
      "name": "person",
      "fields": [
        {
          "name": "name",
          "type": "string",
          "isKey": true
        },
        {
          "name": "email",
          "type": "string",
          "validateExp": "[a-zA-Z0-9]",
          "isKey": true
        },
        {
          "name": "mobile",
          "type": "string"
        },
        {
          "name": "status",
          "type": "string"
        },
        {
          "name": "last_Modified",
          "type": "string"
        }
      ]
    }
  ]
}
```
- Note: Even though "version" is given in the above json and below yaml file, as of now there is no schema validation against any versions of the file.

### Here is the simple yaml configuration for http | mongo project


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
- name: person
  fields:
  - name: name
    type: string
    isKey: true
  - name: email
    type: string
    validateExp: "[a-zA-Z0-9]"
    isKey: true
  - name: mobile
    type: string
  - name: status
    type: string
  - name: last_Modified
    type: string
```

### Here is the simple json configuration for http | sql project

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
      "name": "person",
      "fields": [
        {
          "name": "name",
          "type": "string",
          "isKey": true
        },
        {
          "name": "email",
          "type": "string",
          "validateExp": "[a-zA-Z0-9]",
          "isKey": true
        },
        {
          "name": "mobile",
          "type": "string"
        },
        {
          "name": "status",
          "type": "string"
        },
        {
          "name": "last_Modified",
          "type": "string"
        }
      ]
    }
  ]
}
```

### Here is the simple yaml configuration for http | sql project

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
- name: person
  fields:
  - name: name
    type: string
    isKey: true
  - name: email
    type: string
    validateExp: "[a-zA-Z0-9]"
    isKey: true
  - name: mobile
    type: string
  - name: status
    type: string
  - name: last_Modified
    type: string
```
_json to yaml conversion online. The credit goes to https://www.json2yaml.com/_

- Here is the sample mappings configuration **mappings.json file** for 2st kind of configuration.

``` json
{
    "http_mongo": [
        {
            "opType": "directories",
            "src": "models",
            "dst": ""
        },
        {
            "opType": "directories",
            "src": "interfaces",
            "dst": ""
        },
        {
            "opType": "directories", 
            "src": "database",
            "dst": ""
        },
        {
            "opType": "directories",
            "src": "handlers",
            "dst": ""
        },
        {
            "opType": "static-files",
            "src": "static/databases/mongo/database.static",
            "dst": "database/database.go"
        },
        {
            "opType": "static-files",
            "src": "static/containers/Dockerfile",
            "dst": "Dockerfile"
        },
        {
            "opType": "static-files",
            "src": "static/helper/helper.static",
            "dst": "helper/helper.go"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/models",
            "dst": "models",
            "ext":".go"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/interfaces",
            "dst": "interfaces",
             "ext":".go"    
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/database/mongo/db",
            "dst": "database",
            "ext":"go" 
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/http/handlers",
            "dst": "handlers"         
        },
        {
            "opType": "single-file-templates",
            "src": "templates/config",
            "dst": "application.json"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/main",
            "dst": "main.go"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/docker-compose",
            "dst": "docker-compose.yaml"
        }
    ],
    "http_sql_pg": [
        {
            "opType": "directories",
            "src": "models",
            "dst": ""
        },
        {
            "opType": "directories",
            "src": "interfaces",
            "dst": ""
        },
        {
            "opType": "directories", 
            "src": "database",
            "dst": ""
        },
        {
            "opType": "directories",
            "src": "handlers",
            "dst": ""
        },
        {
            "opType": "static-files",
            "src": "static/databases/sql/postgres/database.static",
            "dst": "database/database.go"
        },
        {
            "opType": "static-files",
            "src": "static/containers/Dockerfile",
            "dst": "Dockerfile"
        },
        {
            "opType": "static-files",
            "src": "static/helper/helper.static",
            "dst": "helper/helper.go"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/models",
            "dst": "models"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/interfaces",
            "dst": "interfaces"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/database/sql/db",
            "dst": "database"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/http/handlers",
            "dst": "handlers"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/config",
            "dst": "application.json"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/main",
            "dst": "main.go"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/docker-compose",
            "dst": "docker-compose.yaml"
        }
    ]
}
```
- mappings are key,Value based (yes json itself is). What that means here is from the above mappings.json file, we have two keys at the root.

-  "http_mongo": This key is used to create directories, static-files,single-file-templates,multiple-file-templates for http+mongo specific project type.

- "http_sql_pg":This key is used to create directories, static-files,single-file-templates,multiple-file-templates for http+sql+postgres specific project type.

- As a plugin developer, if you want to add a new type of the project , example grpc+mongo then you have to create a new mappings key(lets say "grpc_mongo") and corrospinding opType , src and dst entries respectively.

- "opType":"directories" creates directories, if they dont exist.

-  "opType": "static-files" creates/ copies file from source to destination. Usually files those dont need of any template data manuplation,  copied as it is are called as static-files. Example there database connection container files, helper packages etc.

-  "opType": "single-file-templates" creates only one file. Any time one file to be created from a template, it must be "single-file-template". Example Dockerfile, main.go etc.

-  "opType": "multiple-file-templates" creates multiple files based on number of models given in the user config(The config supplied by the user). Example models,handlers, databases create more than one file in each directory. each model has one file, each model from config creates one file each handlers, each model in config creates one file each in databases etc.

- "dst" field is "" that means the destination is root.

- "ext" is not a mandatory filed in mappings json.

- If no ext is given automatically it taks .go as the file extension.

- if . is not given in ext, automatically . is prefixed to the extension.

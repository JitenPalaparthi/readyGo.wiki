# Mappings Configuration

**Mappings:** Configuration that is used for the pipeline mappings for each specific type of the project.This configuration is used by the template developer, currently the developers developing readyGo project.The name of the file is mappings.json. This will not be applied but developer can change it according to file generation requirements.Changing of mappings happen in rare cases as and when developer has a special requirement in their project.

- The name of the mappings file is standard in **readyGo**. That means unlike user supplied configs file mappings.json doen't change.

- Here is the sample mappings configuration **mappings.json** file.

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
            "opType": "directories",
            "src": "protos",
            "dst": ""
        },
        {
            "opType": "static-files",
            "src": "static/common/databases/mongo/database.static",
            "dst": "database/database.go"
        },
        {
            "opType": "static-files",
            "src": "static/http/helper/helper.static",
            "dst": "helper/helper.go"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/models",
            "dst": "models"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/interfaces",
            "dst": "interfaces"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/database/mongo/db",
            "dst": "database"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/http/handlers",
            "dst": "handlers"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/common/config",
            "dst": "application.json"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/http/main",
            "dst": "main.go"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/common/docker-compose",
            "dst": "docker-compose.yaml"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/common/Dockerfile",
            "dst": "Dockerfile"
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
            "opType": "directories",
            "src": "protos",
            "dst": ""
        },
        {
            "opType": "static-files",
            "src": "static/common/databases/sql/postgres/database.static",
            "dst": "database/database.go"
        },
        {
            "opType": "static-files",
            "src": "static/http/helper/helper.static",
            "dst": "helper/helper.go"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/models",
            "dst": "models"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/interfaces",
            "dst": "interfaces"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/database/sql/db",
            "dst": "database"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/http/handlers",
            "dst": "handlers"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/common/config",
            "dst": "application.json"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/http/main",
            "dst": "main.go"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/common/docker-compose",
            "dst": "docker-compose.yaml"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/common/Dockerfile",
            "dst": "Dockerfile"
        }
    ],
    "grpc_mongo": [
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
            "opType": "directories",
            "src": "protos",
            "dst": ""
        },
        {
            "opType": "static-files",
            "src": "static/common/databases/mongo/database.static",
            "dst": "database/database.go"
        },
        {
            "opType": "static-files",
            "src": "static/http/helper/helper.static",
            "dst": "helper/helper.go"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/models",
            "dst": "models"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/interfaces",
            "dst": "interfaces"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/common/database/mongo/db",
            "dst": "database"
        },
        {
            "opType": "multiple-file-templates",
            "src": "templates/grpc/handlers",
            "dst": "handlers"
        },
         {
            "opType": "multiple-file-templates",
            "src": "templates/grpc/protofile",
            "dst": "protos",
            "ext":"proto"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/grpc/main",
            "dst": "main.go"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/common/docker-compose",
            "dst": "docker-compose.yaml"
        },
        {
            "opType": "single-file-templates",
            "src": "templates/common/Dockerfile",
            "dst": "Dockerfile"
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

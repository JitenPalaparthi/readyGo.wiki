# Mappings Configuration

**Mappings:** Configuration that is used for the pipeline mappings for each specific type of the project.This configuration is used by the template developer, currently the developers developing readyGo project.All mappings are in box/configs/mappings directory. This will not be applied but developer can change it according to file generation requirements.Changing of mappings happen in rare cases as and when developer has a special requirement in their project.

- The name of the mappings file is standard in **readyGo**. That means unlike user supplied configs file mappings json files do change.

- Here is the sample mappings configuration **box/configs/mappings/xxxxxxxxxxxxxxx** file.

``` json
{
    "data": [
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
            "opType": "directories",
            "src": "messaging",
            "dst": ""
        },
        {
            "opType": "directories",
            "src": "scripts",
            "dst": ""
        },
        {
            "opType": "static-files",
            "src": "lang/go/static/common/databases/mongo/database.static",
            "dst": "database/database.go"
        },
        {
            "opType": "static-files",
            "src": "lang/go/static/http/helper/helper.static",
            "dst": "helper/helper.go"
        },
        {
            "opType": "static-files",
            "src": "lang/go/static/messaging/nats/connection.static",
            "dst": "messaging/connection.go"
        },
        {
            "opType": "static-files",
            "src": "lang/go/static/messaging/nats/messaging.static",
            "dst": "messaging/messaging.go"
        },
        {
            "opType": "static-files",
            "src": "lang/go/static/models/models.static",
            "dst": "models/models.go"
        },
        {
            "opType": "multiple-file-templates",
            "src": "lang/go/templates/common/models",
            "dst": "models"
        },
        {
            "opType": "multiple-file-templates",
            "src": "lang/go/templates/common/interfaces",
            "dst": "interfaces"
        },
        {
            "opType": "multiple-file-templates",
            "src": "lang/go/templates/common/database/mongo/db",
            "dst": "database"
        },
        {
            "opType": "multiple-file-templates",
            "src": "lang/go/templates/grpc/handlers",
            "dst": "handlers"
        },
        {
            "opType": "multiple-file-templates",
            "src": "lang/go/templates/grpc/protofile",
            "dst": "protos",
            "ext": "proto"
        },
        {
            "opType": "single-file-templates",
            "src": "lang/go/templates/grpc/main",
            "dst": "main.go"
        },
        {
            "opType": "single-file-templates",
            "src": "lang/go/templates/common/docker-compose",
            "dst": "docker-compose.yaml"
        },
        {
            "opType": "single-file-templates",
            "src": "lang/go/templates/common/Dockerfile",
            "dst": "Dockerfile"
        },
        {
            "opType": "exec",
            "src": "lang/go/templates/common/init.exec",
            "dst": "scripts/init.sh"
        }
    ]
}
```
- mappings are key,Value based (yes json itself is). What that means here is from the above mappings.json file, we have two keys at the root.

-  "http_mongo": This file is used to create directories, static-files,single-file-templates,multiple-file-templates for http+mongo specific project type.

- "http_sql_pg":This file is used to create directories, static-files,single-file-templates,multiple-file-templates for http+sql+postgres specific project type.
- The supplied projectType through readyGo -t XXXXXXXXXXXXX and the mappings file name must be same. i.e ``` readyGo gen -f mongosample.json ``` Here based on the contents of the file(APISpec , DataBaseSpec and MessageingSpec) automatically mapping is picked. If apiSpec.Kind=http and databaseSpec.name=mongo then automatically , http_mongo.json file is picked from the box/configs/mappings directory.

- As a plugin developer, if you want to add a new type of the project , example grpc+mongo then you have to create a new mappings file(lets say "grpc_mongo.json") and corrospinding opType , src and dst entries respectively.

- "opType":"directories" creates directories, if they dont exist.

-  "opType": "static-files" creates/ copies file from source to destination. Usually files those dont need of any template data manuplation,  copied as it is are called as static-files. Example there database connection container files, helper packages etc.

-  "opType": "single-file-templates" creates only one file. Any time one file to be created from a template, it must be "single-file-template". Example Dockerfile, main.go etc.

-  "opType": "multiple-file-templates" creates multiple files based on number of models given in the user config(The config supplied by the user). Example models,handlers, databases create more than one file in each directory. each model has one file, each model from config creates one file each handlers, each model in config creates one file each in databases etc.

- "opType": "exec" creates a file and it is supposed to be a shell script file or a bat file. Example of this file is once the project is created , the readyGo runtime may have to execute few commands or some shell scripts. Examples are the ``` git init ``` should run , or ``` go mod init project_name ```. 

- "dst" field is "" that means the destination is root.

- "ext" is not a mandatory filed in mappings json.

- If no ext is given automatically it taks .go as the file extension.

- if . is not given in ext, automatically . is prefixed to the extension.

# readyGo (CLI)Commond Line Interface

- To print version information on the screen.

    ``` readyGo version ```

- To print available commands and help 

    ``` readyGo help ```

- To create a project

    ``` readyGo apply -f config_file.yaml ```
    or 
    ``` readyGo apply --filename config_file.json ```

- readyGo apply command supports both json and yaml | yml formats.

- User must pass config_file along with followed by apply command. There is no default configuration. For more halp on configuration file format [check here](https://github.com/JitenPalaparthi/readyGo/wiki/Configurations)

- readyGo supports various project types by using --type or -t . If no --type is specified , it takes http_mongo as the default type with the configuration kinds are http and mongo respectively.

- TO get more help on apply command 

    ``` readyGo apply --help ```

- To create http and mongo database project . If no type is given , the default type is taken as http_mongo

    ``` readyGo apply --filename config_file.yml -t http_mongo ```

- To create http and mongo database with nats support project . If no type is given , the default type is taken as http_mongo

    ``` readyGo apply --filename config_file.yml -t http_mongo_nats ```

- To create http and sql database project . The below command is specific to sql postgres database. Later http_sql_mysql , http_sql_cockroach http_sql_sqlserver , http_sql_oracle etcc will be available

    ``` readyGo apply --filename config_file.json --type http_sql_pg ```

- To create grpc and mongo database project 

    ``` readyGo apply --filename config_file.yml -t grpc_mongo ```

- To crate grpc and sql database project. The below command is specific to sql postgres database. Later grpc_sql_mysql , grpc_sql_cockroach grpc_sql_sqlserver , grpc_sql_oracle etcc will be available

    ``` readyGo apply --filename config_file.yml -t grpc_sql_pg ```

- To identify linter issues in created project 

    ``` readyGo apply --filename config_file.yml -t http_mongo --lint=true ```



<em> Note: config_file.yml or config_file.json is the file that user has to crate based on their reqirement <em>



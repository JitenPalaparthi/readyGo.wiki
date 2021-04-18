# readyGo (CLI)Commond Line Interface

- To print version information on the screen.

    ``` readyGo version ```

- To print available commands and help 

    ``` readyGo help ```

- To create a project

    ``` readyGo gen -f config_file.yaml ```
    or 
    ``` readyGo gen --filename config_file.json ```

- readyGo gen command supports both json and yaml | yml formats.

- User must pass config_file followed by gen command. There is no default configuration. For more halp on configuration file format [check here](https://github.com/JitenPalaparthi/readyGo/wiki/Configurations)

- TO get more help on gen command 

    ``` readyGo gen --help ```


- To identify linter issues in created project 

    ``` readyGo gen --filename config_file.yml --lint=true ```


- To validate the config file before going to apply / generate ,

    ``` readyGo validate --filename config_file.json ```


<em> Note: config_file.yml or config_file.json is the file that user has to crate based on their reqirement <em>



![Architecture](https://github.com/JitenPalaparthi/readyGo/blob/master/architecture.png)

* There are three components in **readyGo** project

1. Configurator: Takes the incoming file and stores it in in memory for Generate usage
2. Mappings: Takes mappings file(stored inside the application box/configs/mappings.json) and stores in memory for Generate usage
3. Generate: Takes input from configurator and mappings and generates Directories, Sigle-Files , Multiple-Files. (Future versions will contain shell executor as well as the future requirements demand)

### According to the above diagram here are the steps.

Step 1. User gives a .json or .yaml configuration file through readyGo CLI. ``` readyGo apply -f config.json ```

Step 2. The configuration processor or engine takes the input document and loads it into the generate engine through in memory key/value storage(This step is done by Generate engine with the help of configuration)

Step 3. The mappings processor or engine takes the mappings.json file(stored inside the binary), loads it into in memory key/value storage. This key/value storage data is used by generate engine to generate files based on mappings.

Step 4. The generate engine takes input from configuration key/value data and mappings key/value data and generate Directories & Single Files based on templates and Multiple Files based on templates.

Step 5. The output is generated as golang project directory and respective files for the type of the project to run.
The sfdcCommander can create a dump of the meta data configguration of your Salesforce.com's org.

The database is created by executing the '--renderxls' command.

Example: 
     java -jar sfdcCommander.jar --renderxls -c config/configfile.properties

It will create a folder structure below the %% directory of the sfdcCommander config file. 

For each metadata type, a separate subdirectory is created and for each meta data object, a separate file is created with the name of the meta data object. The file contains the meta data for the specific object as XLS file.

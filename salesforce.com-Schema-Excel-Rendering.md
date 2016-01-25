![ExcelExportIcon](https://camo.githubusercontent.com/639c82b2145dc78424dc3d4f7c32a4bff1491613/687474703a2f2f7374617469632e666f7263652d626f782e636f6d2f696d672f736368656d612d6578706f72742e706e67)

The sfdcCommander can create a dump of the meta data configguration of your Salesforce.com's org.

The database is created by executing the '--renderxls' command.

Example: 
     'java -jar sfdcCommander.jar --renderxls -c config/configfile.properties'

It will create a folder structure below the 'xls.path' directory of the sfdcCommander config file. 

For each metadata type, a separate subdirectory is created and for each meta data object, a separate file is created with the name of the meta data object. The file contains the meta data for the specific object as XLS file.

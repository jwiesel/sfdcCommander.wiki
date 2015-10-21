# Welcome to the sfdcCommander wiki!
Once configured sfdcCommander offers you helpful features to save a lot of time in the administration of your salesforce.com Organizations

## Features
### [salesforce.com Tech-Docu Generator](salesforce.com-tech-docu-generator)
The Tech-Docu Generator creates a complete system documentation for your salesforce-Orgs with only one click! This is especially helpful, if you need an easy to access and always up-to-date documentation for your salesforce-Orgs. The documentation contains most of the salesforce entities like Objects, Page-Layouts, Profiles, Permission-Sets, etc. Furthermore the documentation is very user-friendly. Page-Layouts are displayed in the documentation like they are shown in salesforce.com when you view them.
### salesforce.com Database-Backup
Need an easy to analyze and complete backup of you salesforce-Org? Why not create a database-snapshot into a local database? The Database-Backup generates a complete copy of your Org into Sqlite. Therefore you can review the entire data, analyze it using SQL, etc.
### salesforce.com Schema-Export
The Schema-Export offers you the ability to generate a complete Object-Schema into a Microsoft Excel-Sheet for every object at the same time. You can easily store the complete structure of your data model with only one click. This is especially helpful if separate files are needed in your documentation, if you want to share the schema of only one special object or if you want to process the data model in a certain way. 
### salesforce.com Metadata-Downloader
The Metadata-Downloader does a complete download of your Org-Metadata to your local hard-drive.
## Drafted Features
When I started implementing sfdcCommander I had a lot of different ideas in mind how to ease the day of a salesforce-administrator. The following features were only started but not completed. Interested Java-developers might use the inspiration to complete the following features.
### Metadata-Comparison
Idea: Ensure an identical Org-Setup after a deployment from one salesforce-Org to another or just for two different salesforce-Orgs. I started the implementation of a metadata-comparison to find out, which things are differently setup in different salesforce-Orgs by downloading the metadata of both orgs and comparing the XML automatically.
### Version Control for salesforce.com
Idea: Download the metadata of a salesforce-Org and put it under version-control in Subversion. This gives you the possibility to review changes made since the last commit to a subversion repository (e.g. since the last release, month or day)
## Good to know
This tool has been developed by my to avoid writing technical documentations and to be able to analyze salesforce.com data using SQL. As it was just a fun-project in my free time, I did not optimize it like I would do when implementing a business-application at work. Furthermore I developed an online-service which follows a more-generic approach of salesforce.com metadata-analysis (e.g. instead of XSLT for the documentation). I think the tool itself can be helpful and if you are a Java-Developer working with salesforce.com it is a very good starting point for the implementation of further ideas.
### Development Environment
* Windows 7 64bit
* Eclipse-IDE
* Maven Dependency Management
* Git (of course :-) )
* Windows Installer Xml Compiler (if you want to generate a Windows-installer)
* Various open-source libraries managed by Maven

### Build Process
This project uses Travis-CI for it's builds.
Current build status: [![Build Status](https://travis-ci.org/jwiesel/sfdcCommander.svg?branch=master)](https://travis-ci.org/jwiesel/sfdcCommander)

### How to configure & start sfdcCommander?
* The configuration contains one property-file per salesforce-Org.
* Simply enter your data (Org-Name, credentials, output-folders) like shown in "config/sampleOrg.properties"
* You can afterwards start any command by typing in the following

`java -jar sfdcCommander.jar --<command> -c config/SampleOrg.properties`
* Example for Tech-Docu generation

`java -jar sfdcCommander.jar --render -c config/SampleOrg.properties`

## What else?
I am very curious for any kind of feedback! Again: I only developed the tool in my free-time, but I hope this tool helps!
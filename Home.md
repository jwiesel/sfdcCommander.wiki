# Welcome to the sfdcCommander wiki!
Once configured sfdcCommander offers you helpful features to save a lot of time in the administration of your salesforce.com Organizations

## Features
### [salesforce.com Tech-Docu Generator](salesforce.com-tech-docu-generator)
The Tech-Docu Generator creates a complete system documentation for your salesforce-Orgs with only one click! This is especially helpful, if you need an easy to access and always up-to-date documentation for your salesforce-Orgs. The documentation contains most of the salesforce entities like Objects, Page-Layouts, Profiles, Permission-Sets, etc. Furthermore the documentation is very user-friendly. Page-Layouts are displayed in the documentation like they are shown in salesforce.com when you view them.
### salesforce.com Database-Backup
Need an easy to analyze and complete backup of you salesforce-Org? Why not create a database-snapshot into a local database? The Database-Backup generates a complete copy of your Org into Sqlite. Therefore you can review the entire data, analysze it using SQL, etc.
### salesforce.com Metadata-Downloader
The Metadata-Downloader does a complete download of your Org-Metadata to your local hard-drive.

## Good to know
This tool has been developed by my to avoid writing technical documentations and to be able to analyze salesforce.com data using SQL. As it was just a fun-project in my free time, I did not optimize it like I would do when implementing a business-application at work. Furthermore I developed an online-service which follows a more-generic approach of salesforce.com metadata-analysis (e.g. instead of XSLT for the documentation). I think the tool itself can be helpful and if you are a Java-Developer working with salesforce.com it is a very good starting point for the implementation of further ideas.
### Development Environment
* Windows 7 64bit
* Eclipse-IDE
* Maven Dependency Management
* Git (of course :-) )
* Windows Installer Xml Compiler (if you want to generate a Windows-installer)
* Various open-source libraries managed by Maven

## What else?
I am very curious for any kind of feedback! Again: I only developed the tool in my free-time, but I hope this tool helps!
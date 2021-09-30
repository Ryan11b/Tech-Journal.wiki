# Creating Custom GPO

## In this lab we created a custom group policy that included code that is executed when a user logs in.
* [Custom GPO Creation](https://docs.google.com/document/d/1GLfW4z-023qVUfrzK76INMUJPTmSs0QNOtCgbji28-k/edit?usp=sharing)

* It was good to get back into the Group Policy settings, because I was shaky with it last time. This time I felt more confident navigating through everything. The biggest issue I ran into during the lab was a typo in the code that took a while to get figured out. It was pretty frustrating, but I'm glad that was the only issue.

# [The Code](https://github.com/Ryan11b/DNE-255-FA21/commit/7865de042df682acea96379fdfc38d6bc650932e)

## Powershell Script

* The environment variables are used by Windows to find the path to well-known locations. 
* $ENV:USERPROFILE  defaults to C:\Users\<username>
* where <username> is the user that authenticated.  For example the user profile for the user ddunston-adm would be:  c:\users\ddunston-adm

* $Env:USERPROFILE
Prevents having to write a separate script for every user in the organization.  It uses the Windows environment variable which is set when the user authenticates.

* Out-File is a cmdlet to write results as a string to a regular file. 
* -Append is used so that when Out-File is invoked, it will open the file and jump to the bottom of it and then write the results.

## .bat Script

* It is important that you select “Save as Type” so that the file does not have a .txt extension, it needs the .bat extension.

* The .bat extension is based on Windows older scripting language batch programming. 

* The command above will run the cmd.exe program and start powershell.  Then set the ExecutionPolicy to “Bypass.”  That allows the Powershell script to run only for that one logon session.  The default on Windows is not to allow Powershell scripts or files with .ps1 extensions so Bypass means to run it for the current session.  Then the -file  means to execute the Powershell script.  The %~dp0 is a batch programming shortcut which expands the full path to the location of the script.  Batch scripts are executed by giving the file a .bat extension.  Windows treats it as an executable.

 



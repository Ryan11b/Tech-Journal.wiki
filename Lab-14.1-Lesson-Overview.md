# Lab 14.1 Capturing FTP Credentials
## In this lab we connected to an FTP server, and uploaded and downloaded content to and from our own directories. We also and captured the tcp stream in wireshark and identified the security flaws of FTP connection. 

### FTP Server Commands
* Connecting to a FTP Server from the Command Line
> ```ftp -i``` followed by the server ip. Ex. ```ftp -i 10.0.17.100```
>> You may be prompted for a login/password
* Entering Passive mode
> ```passive```
* Accessing Directory
> ```ls```
* Uploading a File
> ```put``` followed by the file. Ex. ```put supersecret.txt```
* Downloading a File
> ```get``` followed by the file. Ex. ```get supersecret.txt```
* Exiting FTP 
> ```quit```

### Example of Command Line
![TECHJOURNALBASE1](https://user-images.githubusercontent.com/78172218/116323960-25b86180-a78d-11eb-82bd-b8591038dea9.JPG)
![techpart2](https://user-images.githubusercontent.com/78172218/116324085-6b752a00-a78d-11eb-9eab-f8ffd0787dcf.JPG)

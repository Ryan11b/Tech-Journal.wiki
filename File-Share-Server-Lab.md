# Setting up a Fileshare 


## Server Side

### Configure your file server settings
* Edit network configuration (Static IP, DNS Server, etc) [Guide](https://github.com/Ryan11b/DNE-255-FA21/blob/main/Week10/class/Editing%20Network%20Config%20From%20CMD.pdf)


* Change host name ``` wmic computersystem where caption="current hostname" rename *Desired Hostname*``` 
![rename-pc-name-from-command](https://user-images.githubusercontent.com/78172218/139715826-b70f8a80-eb50-4aeb-9fbe-59371f3607bf.png)


* Add to domain ```add-computer –domainname *Domain Name* -Credential *Administrator account name* -restart –force```
![Figure1151-590x70](https://user-images.githubusercontent.com/78172218/139715513-b27e894a-1d21-456e-bc48-642ddb14bf39.jpg)
 

## Domain Controller Side

### Use Server Manager to set up file server
* Resource: [File Server Install and Configuration](https://drive.google.com/file/d/1Vzy1yiWQXnRuT8ewWT03NGK02WY9X1DA/view?usp=sharing)
* Make sure you're adding the role to the right server

### Creating Group Policies that Map Drives

* Resource: [Creating New Shares](https://drive.google.com/file/d/1cyJlj_sc9coC9_4lOwCnFaeVSftnMRa1/view?usp=sharing)
* Resource: [Mapping Drives using Group Policy](https://drive.google.com/file/d/1AoMf89lX316BReE6JYIdMSrS6bMVvbwo/view?usp=sharing)
* Resource: [My Lab](https://docs.google.com/document/d/1mzdoGXSuWsyvQtmL_-YAJMW1-ubzAQUUTTTisDariM0/edit?usp=sharing)
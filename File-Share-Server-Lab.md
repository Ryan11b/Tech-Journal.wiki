# Setting up a Fileshare 


## Server Side

### Configure your file server settings
* Edit network configuration (Static IP, DNS Server, etc) [Guide](https://github.com/Ryan11b/DNE-255-FA21/blob/main/Week10/class/Editing%20Network%20Config%20From%20CMD.pdf)


* Change host name ``` wmic computersystem where caption="current hostname" rename *Desired Hostname*``` 
![rename-pc-name-from-command](https://user-images.githubusercontent.com/78172218/139715826-b70f8a80-eb50-4aeb-9fbe-59371f3607bf.png)


* Add to domain ```add-computer –domainname *Domain Name* -Credential *Administrator account name* -restart –force```
![Figure1151-590x70](https://user-images.githubusercontent.com/78172218/139715513-b27e894a-1d21-456e-bc48-642ddb14bf39.jpg)



## Domain Controller Side
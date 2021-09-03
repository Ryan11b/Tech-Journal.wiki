# Lab 02 Server 2019, ADDS, and DNS
## In this lab we worked with local server manager and configured the local server to be the primary domain controller. This included configuring the host name and IPv4 settings like we did in the last lab and promoting it to a domain controller after assigning it an active directory domain role. We also added users with different levels of priveleges and a workstation to the domain.

### **Adding New Users**
* AD DS->Right Click Server->Active Directory Users and Computers->Right Click "Users"->New->User
![adding user](https://user-images.githubusercontent.com/78172218/132063909-ba7a2ef4-e9e1-47e7-9d43-17da15e87a99.JPG)
![new user2](https://user-images.githubusercontent.com/78172218/132063916-d2cb5bd7-f62c-4a87-b297-62e877cea594.JPG)



### **Adding New User to a Group**
* Right Click New User->Add to Group (Can be used to escalate priviledge of user)

### ***Creating a DNS Record***
* DNS->DNS Manager->Expand Forward Lookup Zone->New Host (A or AAAA name)->Add the workstation name/IP->Check PTR
### **Reverse DNS**
* DNS->DNS Manager->Reverse Lookup Zone->New Zone-> Add the Network ID-> Undo/ReCheck PTR record check boxes and refresh



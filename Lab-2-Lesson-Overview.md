# Lab 2.1 Small LAN with Xubuntu
## Virtually accessing a VM running Xubuntu we set up and secured our user profile, accessed our IP and MAC information, used OUI tools to identify our network adapter, and downloaded net tools to gather more information about our network.
### User Info
* Setting up users and changing passwords is pretty intuitive with the GUI in Xubuntu. Accessing user settings gives you the ability to creat users and manage their account type and permissions. We created new users with administrative privileges and new log in credentials.

![TECH JOURNAL USer](https://user-images.githubusercontent.com/78172218/107552296-4c5cf800-6ba1-11eb-9e8e-4191f35fe35e.PNG)

### Displaying ARP Cache
* The ARP cache is a place where addresses that you have successfuly connected with are stored and you are able to view them. In the lab we pinged three seperate addresses and later viewed them in the ARP cache. To access the arp cache in xubuntu we had to install network tools. After the installation of the tools we were able to access the ARP cache by using the command arp -a, allowing us to see the locations we had previously pinged.

Here is the installation and my first arp -a executed

![Del6](https://user-images.githubusercontent.com/78172218/107553327-a611f200-6ba2-11eb-8826-b325e1c8798b.PNG)

* After pinging some addresses and re executing the arp -a command you can see how the ARP cache has changed and now there are more locations and their MAC addresses stored. 

![Del7](https://user-images.githubusercontent.com/78172218/107553339-a90ce280-6ba2-11eb-8577-e8f7a9c33aca.PNG)

###




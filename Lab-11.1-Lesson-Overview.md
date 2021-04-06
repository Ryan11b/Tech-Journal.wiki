# Lab 11.1 VLANs In Packet Tracer
## In this lab we configured 3 seperate VLANs in packet tracer. We learned how to configure and connect switches so that there were multiple VLANs being supported by each switch. This required some new port configurations that we haven't done yet, access ports for the VLANs and Trunk ports to connect the switches.

### Configuring the VLAN
* Select the switch you are configuring -> Config -> Under 'Switching' go to VLAN Database -> Enter VLAN Number and Name -> Add

![ConfiguringVLAN](https://user-images.githubusercontent.com/78172218/113776642-1e56e880-96f8-11eb-85f9-2436a22703d7.PNG)

* You should see the VLAN populate once you add it

![configvlan2](https://user-images.githubusercontent.com/78172218/113776632-1b5bf800-96f8-11eb-9248-52a951512093.PNG)

### Configuring Access Ports
* Select the switch you are configuring -> Config -> Under Interface select your port -> Make sure the port type is Access -> 
Select the VLAN you want in the drop down menu 

![AccessPortConfig](https://user-images.githubusercontent.com/78172218/113777109-a50bc580-96f8-11eb-9322-4cfcd687e01c.PNG)

* Make sure that all you PC's that are configured for this VLAN are connected through ports that are configured accordingly 

### Configuring Trunk Port
* Select the switch you are configuring -> Config -> Select the port you are using to connect your switches -> Make sure port type is Trunk -> Make sure that all VLANs that you want to traffic through the port are selected under the VLAN drop down menu

![TrunkPortConfig](https://user-images.githubusercontent.com/78172218/113777589-485cda80-96f9-11eb-94d4-5554c4e58def.PNG)

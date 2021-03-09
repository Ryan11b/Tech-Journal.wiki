# Lab 6.1 Implementing a VLSM Network

## In this lab we re configured the network we made in the previous lab 5.2. We changed the subnets and switched around some IP's to make better use of the network space we had. I learned a lot of CLI commands that are useful and also got a better understanding of how subnet masks are iplemented in a network. 

### CLI Commands

* Saving Router Configuration
> ```copy running-config st```

![saving config](https://user-images.githubusercontent.com/78172218/110373038-0585e500-801d-11eb-9ff2-7c885e88404d.PNG)

* Changing Host Name
> Enter Configuration using command ```conf t``` once you've done that you can use the command ```hostname``` followed by what you want the name to be.

![techjournalhostnamecli](https://user-images.githubusercontent.com/78172218/110373322-5eee1400-801d-11eb-8345-db2b30f9153e.PNG)

* Changing RIP versions
> Enter configuration and use the command ```router rip``` followed by ```version 2```

![techjournalrouterrip2](https://user-images.githubusercontent.com/78172218/110373552-9e1c6500-801d-11eb-9031-1bc4201c1895.PNG)

>> You can check to make sure the version changed by going to config-> RIP

![techjournalrouterrip22](https://user-images.githubusercontent.com/78172218/110373561-9f4d9200-801d-11eb-9710-e39d6d5afae7.PNG)

* Showing IP Route
> ```show ip route```
>> It looks like this 

![Del1](https://user-images.githubusercontent.com/78172218/110374023-2a2e8c80-801e-11eb-85e3-0194c77bab7e.PNG)


### Calculating Subnetting Schemes

* I'm still learning this as we go, but your CIDR is determined by the size of the network and the amount of hosts. A /30 CIDR has room for 4 hosts, but you need to subtract 2 to get the number of usable hosts, because one is the network ID and one is the broadcast address I think. So that leaves two usable hosts. I'm hoping to get a better understanding of calculating everything soon. 

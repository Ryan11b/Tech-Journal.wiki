# Lab 13.1 Layer 4 Activity
## In this lab we used wireshark to capture layer 4 activity between a host and server. We learned a couple new commands in linux as well as new filters in wireshark. We found the IP to a host and tracked the TCP stream in wireshark by filtering the traffic to the specific ports being used.

### Netstat Commands
> Netstat can be used to show protocol (tcp/udp) and local/foreign ip and port information of recent connections
>> ```netstat -tupan```

![techjournal netstat nofilter1](https://user-images.githubusercontent.com/78172218/116138587-ffb69280-a6a2-11eb-9156-f9c93c34f75b.JPG)

> You can also filter your netstat results using the following command
>> ```netstat -tupan | grep``` followed by what you want to filter. Ex ( ```netstat -tupan | grep 132.198``` ) 

![del 2](https://user-images.githubusercontent.com/78172218/116138603-034a1980-a6a3-11eb-9cce-2354a83bd406.JPG)


### Wireshark Filters
> If you want to narrow your search to follow certain ports you can use ```tcp.srcport==``` followed by the port number. Ex ( ```tcp.srcport==49708``` )

![techjournal wireshark filter src port](https://user-images.githubusercontent.com/78172218/116138612-06dda080-a6a3-11eb-9185-6f82c743aab2.JPG)

> You can also follow the tcp stream. (This will change your display filter).
>> Right click the packet in wireshark -> Follow -> TCP Stream
# Lab 5.2 Classful Subnetting

## In this lab we built, configured, and connected networks in Cisco Packet tracer. This lab was a little harder than the other ones, there were more pieces to the puzzle now that we are working with subnetting and multiple routers and switches. If you weren't careful it was easy to miss something and going back and troubleshooting was more tedious. Luckily I didn't run into too many issues. One thing that I need to remember is to save the router configurations once I have them set up. I configured a router and forgot to save and turned it off and the configuration had reset so I had to re configure it. I hopefully won't make that mistake again. 

### Subnetting 
* We created a [IP/Netmask converter](https://docs.google.com/spreadsheets/d/1DpJLVzIvs-qOd9arPvja8oZHZLgHbCpjTkTbkCz4kGE/edit#gid=0) in google sheets that came in handy when setting up/determining the first/last usable IP addresses and the broadcast addresses for our networks and also total/useful hosts.

### RIP/Serial Hardware/Connection
* This was our first experience configuring RIP in a router
> Go to router-> Config-> RIP-> Add network address

![techrip](https://user-images.githubusercontent.com/78172218/110510392-26a80d80-80d1-11eb-8259-df8b33a4b0e5.PNG)

* We also had to connect two routers, which required us to add hardware to them so that we could use the serial connections.
> Go to router-> MAKE SURE ANY CONFIGURATIONS ARE SAVED-> Physical-> Power off router-> drag hardware to slot-> power router back on

![techserial1](https://user-images.githubusercontent.com/78172218/110510405-290a6780-80d1-11eb-9cc1-0044cce32abe.PNG)

> There should now be serial ports available for connecting another router. They should appear under config-> Interface.
>> Make sure that the clock rate is set the same for both routers

![techserial2](https://user-images.githubusercontent.com/78172218/110510416-2ad42b00-80d1-11eb-8764-044807bcb618.PNG)

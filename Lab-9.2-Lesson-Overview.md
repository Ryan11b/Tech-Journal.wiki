# Lab 9.2 Static Routing 2
## In this lab we configured static routes throughout our network using CLI commands so that the hosts on different networks were able to communicate. On a small scale static routing seems pretty simple, you're just paving a single road between networks for the data to flow through. "If network 1 wants to reach network 2 then it goes through here". There doesn't seem to be much to it, which is nice, but I can see where the simplicity of it all has the potential to become a problem. It seems like it would be totally fine in a small network that had no plans on expanding much, but outside of that I'm not sure if I would use it. In addition to tedious configuration, traffic congestion and network reliability are two other problems that I think could arise if this was used at a larger scale.

### Configuring Static Routes using CLI Commands
* Select the router you are configuring -> CLI -> Enter Config mode-> ```config terminal```

![TechJournalStaticCLI](https://user-images.githubusercontent.com/78172218/112681905-b5dd5100-8e45-11eb-9880-76e3ca50624f.PNG)

* The format for setting your ip route is as follows: ```ip route``` The network -> the subnet -> the next hop

* For example if I wanted to reach the network 192.168.10.0/24 and the next hop was 10.10.20.1 I would use the command 
```ip route 192.168.10.0 255.255.255.0 10.10.20.1```

![InkedTechJournal CLI Example1_LI](https://user-images.githubusercontent.com/78172218/112683177-8891a280-8e47-11eb-965d-b1a3702d5a55.jpg)

* You can then view the static routes you have established by using the command ```show ip route``` (make sure to have exited the config mode) or by going to Config -> Routing -> Static in the router UI

![techjournaliprouteexample](https://user-images.githubusercontent.com/78172218/112683502-08b80800-8e48-11eb-8099-0c9206e2b2fb.PNG)

![Techjournal CLI example 2](https://user-images.githubusercontent.com/78172218/112683506-09e93500-8e48-11eb-9387-da3899218d61.PNG)
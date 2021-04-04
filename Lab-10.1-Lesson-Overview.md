# Lab 10.1 RIP v2
## In this lab we configured a network using RIP v2 instead of using static routing to connect networks. We had to enable and configure RIP in each router to connect the networks using various CLI commands so that each network knew how to traverse to their next hop. I personally didn't have much trouble setting this all up, it's much less tedious than static routing. I liked primarily using the Command Line Interface to configure RIP, I tend to want to avoid using it when I can because I find the UI easier to navigate and harder to mess up, but the commands to get RIP up and running are pretty simple and make sense. I think I'm going to try to start utilizing the CLI more in the future, even if there is a UI alternative.

### Enabling and Configuring RIP v2
* To enable RIP v2 go to the router's CLI and ```enable``` -> ```conf t``` -> ```router rip``` -> ```version 2```

![RIP v2](https://user-images.githubusercontent.com/78172218/113522931-8380d180-9572-11eb-92fa-577677c6e0c7.PNG)

* Once you've enabled RIP v2 you can immediately start adding the networks that you are trying to advertise
> You do this by simply using the command ```network``` followed by the network are advertising (Ex. ```network 192.168.30.0``` )

![advertised](https://user-images.githubusercontent.com/78172218/113522926-7368f200-9572-11eb-9bb4-056051f2ced6.PNG)

### Accessing IP Routes
* Once you've configured your RIP on all your routers you can go through and see all of their IP Routes by using the command ```show ip route```

![show ip route](https://user-images.githubusercontent.com/78172218/113522995-10c42600-9573-11eb-98b8-629feb83ea2c.PNG)

* This will show all your routes and advertised connections, essentially a routing table 

![IP Routing Table](https://user-images.githubusercontent.com/78172218/113522997-13bf1680-9573-11eb-9144-9fb35a3814fd.PNG)



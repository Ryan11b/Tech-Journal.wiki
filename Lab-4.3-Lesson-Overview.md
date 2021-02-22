# Lab 4.3 Simulating Foster 202

## In this lab we built a virtual replica of Foster 202's network from the ground up in Cisco Packet Tracer. I was a little intimidated by the idea at first, but once I started the project it just kind of fell into place and was pretty intuitive. Configuring all the interfaces/IP's and watching it all come together in simulation mode was satisfying. I was expecting a hiccup somewhere and thought that the troubleshooting process might be a little difficult, but fortunately everything went smoothly.

### How to Save Configurations on Routers
> Saving the configuration of the router is important, you don't want to configure a bunch of stuff and then lose it all if you were to lose power or experience some other unfortunate event. I'd imagine it would be frustrating.
>> Select the router -> Go to the Config tab -> Settings -> NVRAM -> Save

![Techjournal1f](https://user-images.githubusercontent.com/78172218/108754691-3db50000-7514-11eb-9ad0-c09d0d8ddf85.PNG)


### How to Enable the Router Ports
> When I first attached all of the equipment I wasn't getting a green light to the router from the switches. By default it seems that the router ports aren't enabled. Enabling them is easy.
>> Select Router -> Config -> Interface -> Select the interface -> Make sure "Port Status" is checked On

![TEchJourn Port on](https://user-images.githubusercontent.com/78172218/108755937-e3b53a00-7515-11eb-9315-d028296153f0.PNG)

### Using Simulation Mode to Monitor Specific Packet Protocol
> I went over how to use and edit filters in simulation mode in a previous lesson overview found [here](https://github.com/Ryan11b/Tech-Journal/wiki/Lab-4.1-Lesson-Overview), but the type of traffic I was looking for (HTTP) in this situation isn't under ipv4, its under Misc.

![TJ Box](https://user-images.githubusercontent.com/78172218/108756904-24fa1980-7517-11eb-8868-c2dfc747b8de.PNG)

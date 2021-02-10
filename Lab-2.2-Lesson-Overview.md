#Lab 2.2 Observing Network Activity
## We used Wireshark to monitor and capture network traffic. Our main focus was observing ARP communications.
### ARP communcation
> Watching the ARP reach out to the network in order to find who they wanted to talk to was pretty cool. It reminded me of a substitute teacher taking attendance, where the teacher (who doesn't necessarily know the class and everyone's names) announces a name into the void and one hand pops up to respond to the teacher’s request for an answer. “Is Timothy here?” roughly translates to the broadcast of “who has 10.0.17.52” and then if Timothy or 10.0.17.52 is there it raises its hand or replies, “yeah I’m here, but I prefer Timmy”, Timmy being the MAC address and other info you get in reply to the ping. 
### Clearing ARP in xubuntu vs Windows
> In xubuntu you clear the arp cache by executing ‘sudo ip -s neigh flush all’ in the Command Prompt
In windows you execute ‘arp -a’ to view and ‘arp -d’ to clear the arp cache.

![TECHJOURNAL ARP CACHE](https://user-images.githubusercontent.com/78172218/107549010-52e97080-6b9d-11eb-8996-55a7c2f38f72.PNG)

### How to stop/control number of pings
> One problem I ran into in a previous lab was stopping a ping after I executed it. This lab I learned that you can stop a ping in the command prompt with "ctrl C" which translates to ^C in the command prompt line. You can also determine the amount of times you want to ping by setting a number before executing a ping. You do this by adding -c after the address, followed by the amount of times you want to ping. (-c3) for three pings.

![TECHJOURNAL PING](https://user-images.githubusercontent.com/78172218/107549064-5f6dc900-6b9d-11eb-8e60-effdd93c5732.PNG)

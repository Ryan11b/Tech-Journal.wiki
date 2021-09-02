# Lab 1.1 Network Connectivity 
## By utilizing the command prompt and specific commands we were able to track networking paths, identify server names, see IP addresses of different domains.
### Accessing Command Prompt
* There are three ways to easily access the command prompt in Windows. You can either right click start and select Command Prompt or use the keyboard shortcut Windows Button + X followed by either A or C depending on whether you want admin privileges or not. Alternatively there is also Windows Button + R and then run CMD.
### Commands 
* ipconfig
> Ipconfig is a command used to display a computer's address. Simply type "ipconfig" into the command prompt. By typing "ipconfig /all" you can access MAC information.
* ping
> Ping is a command used to test the connectivity to a  device or location either within or outside your network. This can be done easily typing the command "ping" followed by a IP or web address. 
>> ex:  ping 192.168.0.1  or ping www.google.com
* tracert
> Tracert is a command that allows you to see each router encountered between your PC and the website you are trying to reach. ``` -h ``` allows you to set the number of hops.
>> ex: ``` tracert -h 3 www.google.com ```
* nslookup
> This command is used to query the Domain Name System (DNS) to obtain things like the domain name/ip address mapping or any other specific DNS record. Run the command nslookup, you are then prompted with ">" type the address you are looking for following this prompt. 
 

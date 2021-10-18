# DHCP Windows Server Configuration

In this lab we had to transition our DHCP to a windows server because our Linux based DHCP server was stolen. Once I configured a workstation to have a static IP and could connect to the network again, I used server manager to remotely set up a DHCP role on our second domain server. It was a pretty intuitive process, the only problem I ran into was that even though I checked the box for a restart of the domain server after configuration it never did it so I had to do it again in order for things to authorize and the scope I created to take effect. 

Main source I used to set up the DHCP role. Very easy to follow.

* https://activedirectorypro.com/configure-dhcp-server/

Source I used to help create a new scope (IP range)

* https://docs.microsoft.com/en-us/troubleshoot/windows-server/networking/install-configure-dhcp-server-workgroup



# Ansible
## This is my first exposure to Ansible, a powerful tool to help manage our linux systems. Using what are called playbooks we are able to do some powerful things to groups of our systems all at once. 

* /etc/ansible/hosts is where you can make groups of systems and configuration changes.
![github](https://user-images.githubusercontent.com/78172218/145480838-b52a6aee-d66c-4ab2-ab90-925c923234c9.JPG)
* The servers group I made are both my CentOS7 servers, so when I run a playbook and specify the servers group it will push it to everything under that group. In this case Frodo/Bilbo. It's a lot like organizational units in active directory. You could make different groups and run different playbooks for each.


# NGINX

* nginx is an “open source software for web serving, reverse proxying, caching, load balancing, media streaming, and more. It started out as a web server designed for maximum performance and stability. In addition to its HTTP server capabilities, NGINX can also function as a proxy server for email (IMAP, POP3, and SMTP) and a reverse proxy and load balancer for HTTP, TCP, and UDP servers.”

## NGINX vs Apache ?

From what I’ve read about each, the biggest differences that I see are in the architecture of each software. NGINX seems like it's more efficient, as it's able to handle multiple requests within one thread with its event driven approach, while apache is process driven and creates a new thread for each request. This means that using Apache can lead to more resource consumption depending on the amount of traffic you’re receiving, making nginx a better choice if you’re worried about performance. 
Some of this stuff is going over my head a bit, but they also interpret requests differently from one another. Apache passes requests as file system locations while nginx passes URI to interpret requests. This allows nginx to function as both a web and proxy server, it also means that nginx has a much higher transfer rate than Apache, interpreting and responding to requests more quickly.
Both Apache and Nginx have a great level of security, but nginx has a much smaller code base, making it inherently more secure than Apache. I’m assuming that with less code there's less places open to exploit.

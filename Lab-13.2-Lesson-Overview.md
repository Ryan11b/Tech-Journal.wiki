# Lab 13.2 Clients and Servers
## In this lab we worked in pairs switching between client and server 


### Client Commands
* Curl Command
> ```curl``` is basically a web browser in the command line. 
>> In this situation we used it to connect as a client to the server that our partner had set up, so our command looked something like the following
>>> ```curl http://10.0.17.66:8000``` (the 8000 is the port number)


### Server Commands
* Creating a Directory
> ```mkdir``` followed by the name. Ex. ```mkdir week13```
>> ```cd``` followed by the directory name to change the working directory. Ex. ```cd week13```
* Creating a HTML File in the Directory
> ```echo``` (the contents of the file) ```> index.html```
>> ```ls``` is used to list the files or directories in linux, so using this command while in the "week13" directory will list its files, in this case just the html document we've made.
>>> ```cat``` is a the concatenate command, its used to show the contents of a file. By using the command ```cat index.html``` we can see the contents of the html document, which in this case read "Hello from Ryan".
* Opening the Web Server
> To serve the index we previously created as a web server we used a line of python, ```python3 -m http.server```
* Enabling Firewall on the Server
> To check the status of your firewall you can use the command ```sudo ufw status``` 
>> To enable the firewall use the command ```sudo ufw enable```
>>> To allow certain ports ```sudo ufw allow```port number```/tcp```
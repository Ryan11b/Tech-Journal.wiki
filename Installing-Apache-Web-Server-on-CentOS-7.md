## In this lab we installed apache web server, created an associated A/PTR record, and personalized the default webpage. We also installed PHP, which is a programming language most commonly used to automate server tasks. I found a good resource that I could follow easily which made the process pretty straight forward. 

## Accessing WebRoot in Apache on Linux 

The web root for Apache on most Linux distributions is located at:

/var/www/html

All web pages that users need to access should be located under that directory.  You can have any directory structure you want under the /var/www/html directory.  The default web page that you see when you visit a website such as:  www.google.com is located in a file ‘usually’ named index.html.

There was no file in my directory, so I created a file index.html

## Resources 

* https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7

* https://linuxize.com/post/install-php-7-on-centos-7/

* https://phoenixnap.com/kb/install-php-7-on-centos
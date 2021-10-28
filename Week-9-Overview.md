# Understanding Apache Logs

In this assignment we accessed our apache web server access logs and learned how to read them. We separated some successful connections and unsuccessful connections as well as the meta data attached to them.

![log updated](https://user-images.githubusercontent.com/78172218/139296776-72659a2c-3c00-465c-83a8-e91d2938ce68.PNG)


## Successful Connection

| Field Description | Field Value |
| ------------- | ------------- |
| IP Address of Client  | 10.0.5.150 |
| Date and Time of Request  | 28/Oct/2021 12:01:42  |
| Request Type/Resource being requested  | GET /index.html HTTP/1.1  |
| HTTP Response Status Code  | 200 |
| Size of Object Returned to Client  | 113  |
| Browser Information  | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.54 Safari/537.36  |


## Unsuccessful Connection

| Field Description | Field Value |
| ------------- | ------------- |
| IP Address of Client  | 10.0.5.150  |
| Date and Time of Request  | 28/Oct/2021 10:58:51  |
| Request Type/Resource being requested  | GET /doesnotexist.html HTTP/1.1  |
| HTTP Response Status Code  | 404  |
| Size of Object Returned to Client  | -  |
| Browser Information  | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.54 Safari/537.36  |

## Resources
https://www.sumologic.com/blog/apache-access-log/

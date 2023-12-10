**Apache Logging**

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/928520d8-834e-4de3-8ed4-b4c9d2654c09)


Conduct and experiment similar to the one below where the first search http://web01-yourname/?test=1 (this will be successful and easy to find in the logs) is followed by an http request to a non-existent resource http://web01-yourname/totallyexist.html.


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/52cc9470-d44b-450d-91e4-d68023842cfc)


Go into root on powershell through ssh


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/73bb2cc2-7bd9-4b2b-a783-d1a407a92d70)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/0d726cd1-dd1f-49e6-89a0-460819f94ffa)

The command ‘ls /var/log/httpd’ shows us that we can see error and access logs
The logs are


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/f57855ae-b032-4a78-af09-1b61c4f01d08)


/?test=1

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a58b9441-5b49-48c1-bd03-1e9f4b094c4e)



/totallyexist.html


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/b3bfc344-5bd4-4d79-9fc0-c4df25b43459)


To fill out the table we need, we first need to know what we’re looking at, so we need to commence research


—----------------------
**Research/Links I had used**

https://www.loggly.com/ultimate-guide/apache-logging-basics/

Your Apache Log records events handled by the Apache web server, such as requests from other computers, responses given by Apache, and things done inside of the Apache server.

—----------------

**Access Logs Example**

Your ‘access_log’ stores information about requests coming to the web server, such as what web pages people are viewing, successes and status of web server requests, and how long the server took to respond to the request


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/70543aa4-0403-47b9-b6f7-f10685037eed)

In this instance shown above,

10.0.5.150 - is the IP address of the person making the request

[09/Dec/2023:18:41:58 -0500] - is the timestamp from when the request was made

If there were a section after the timestamp, it would represent how many microseconds it took for the server to process and respond to the request

“GET /?test=1 HTTP/1.1” - is the HTTP request line, showing what was requested, it shows the HTTP method (in this case it was GET), the request URL path (/?test=1), and the HTTP protocol version (HTTP/1.1)

304 - is the HTTP status code that was returned by the server, (304 means not modified)

- (usually a number right after the status code) - is the size of the response in bytes

“Mozilla/5.0 (Windows NT 10.0; WIN64; x64) Apple Webkit/537.36 (KHTML, like Gecko) Chrome/119.0.0.0 Safari/537.36” - is the User-Agent header which tells information about the person’s software and version 


—---------------------

**Log Format Fields**
(things absent are represented by a hyphen)


**Client IP Address** -  is the IP address of the person making the request

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/07e7af50-ad17-4bc4-bb76-0a55f28369ff)


**Remote User Identity/ Remote User **- username of the user who made the HTTP request to said server, it is used to record the authenticated user’s identity when HTTP authentication is in place, most of the time Remote User is not available/not in use.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/7a8e68e8-0a11-47d4-985f-893eaf25e94f)

**Authenticated User Identity** - Shows the remote user’s identity, this is also not often used/is not available


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9627fcc8-9c12-4b98-8d42-7973c0822826)

**Timestamp** - is the timestamp from when the request was made, day, month, year, time, and timezone are included


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/68c20b16-7b8a-455b-8935-baced45bad09)



**Request Line** - is the HTTP request line, showing what was requested, it shows the HTTP method (in this case it was GET), the request URL path (/?test=1), and the HTTP protocol version (HTTP/1.1)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/7875da5f-e0a4-41a0-bedc-324728cf53c6)


**Status Code **-  is the HTTP status code that was returned by the server


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/de2de3aa-0ccb-4ac6-9efd-3806a6743bb8)


**Response Size **- is the size of the response in bytes



![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/35eafd22-5c56-4e9a-b027-da30fcdf1967)



**Referrer **- indicates the URL of the page that referred the person to the current page


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/167f685c-707a-41e6-9eae-742837246244)


**User-Agent** - header which tells information about the person’s software and version


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/e7ec7da0-eae2-4a80-b5e5-21329f916c2b)




**Forwarded For** - an optional field that may show the original person’s IP address when requests are made through proxy servers

**Server Name **- is the hostname or the IP address of the server that received the request


Table:

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a5785b4a-c156-40f6-931f-f687cbeb404e)






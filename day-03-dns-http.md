# Day 3: DNS and HTTP

**DNS:** Translates a domain name like example.com into an IP address.
Your device needs that IP address to reach the server. It is used because humans cant remember ip of each website so its very usefull.

**HTTP request:** It is the message your browser sends to a server asking for something or sending data.
It has a method, a path, headers and sometimes a body.

**HTTP response:** It is the server's reply to that request.
It has a status code, headers and usually a body, such as a web page.

**GET vs POST:** GET asks for data, and any inputs usually go in the URL.
POST sends data in the request body, such as a login form, but it isn't encrypted without HTTPS. HTTPS is HTTP over TLS, which encrypts the message while it travels.

**Status codes:** Numbers that tell how the request went: 2xx success, 3xx redirect.
4xx means a problem with the request (404: not found), 5xx means the server failed.

**Cookies:** Small pieces of data a site asks your browser to store and send back later.
They're often used to keep you logged in. They are used so that when you login into same website , the website knows your last info example, cart , e.t.c.

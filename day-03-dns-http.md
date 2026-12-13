# Day 3: DNS and HTTP

**DNS:** Translates a domain name like example.com into an IP address.
Your device needs that IP address to reach the server.

**HTTP request:** The message your browser sends to a server asking for something or sending data.
It has a method, a path, headers and sometimes a body.

**HTTP response:** The server's reply to that request.
It has a status code, headers and usually a body, such as a web page.

**GET vs POST:** GET asks for data, and any inputs usually go in the URL.
POST sends data in the request body, such as a login form, but it isn't encrypted without HTTPS.

**Status codes:** Numbers that tell how the request went: 2xx success, 3xx redirect.
4xx means a problem with the request (404: not found), 5xx means the server failed.

**Cookies:** Small pieces of data a site asks your browser to store and send back later.
They're often used to keep you logged in.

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


## What I saw in DevTools (Network tab)

**Method:** The page request was a GET, meaning my browser asked the server for the page.

**Status code:** The main page returned 200 (OK). Other requests returned 204, 302 (redirect), 304 (use saved copy) and sometimes 4xx errors.

**Request headers:** Sent by my browser. Host is the site I asked, User-Agent tells my browser and OS, and Accept says what content I can take.

**Response headers:** Sent back by the server. Content-Type says what came back (like text/html), and Set-Cookie asks my browser to store a cookie.

**Why so many requests:** One page triggers many more requests for images, scripts and ads, often to other companies' servers. Ad requests redirect to more ad requests, so the count keeps growing.

**Why this matters for security:** Testing a website means reading and changing these requests, like inputs, cookies and IDs in URLs.



## What I saw in DevTools (Network tab)

| Site | Method | Status | Content-Type | Set-Cookie? |
|---|---|---|---|---|
| example.com | GET | 200 | text/html | no |
| google.com | GET | 200 | text/html | yes |
| github.com | GET | 200 | text/html | yes |

**Request headers:** Sent by my browser. Host is the site I asked, User-Agent tells my browser and OS, and Accept says what content I can take.

**Response headers:** Sent back by the server. Content-Type says what came back, and Set-Cookie asks my browser to store a cookie.

**Same on all sites:** All used GET and returned 200 for the main page.
**Different:** example.com is a simple page and sets no cookies, while bigger sites set cookies and load many extra requests.

**Why so many requests:** One page triggers more requests for images, scripts and ads, often to other companies' servers.

**Why this matters for security:** Testing a website means reading and changing these requests, like inputs, cookies and IDs in URLs.



## Command
`curl -v https://example.com`

## What I saw
- **Request line:** `GET / HTTP/2`. The method (GET), path (/) and HTTP version.
- **Request headers:** `Host`, `User-Agent`, `Accept`. They tell the server who is asking and what I accept.
- **Status code:** `200 OK` (paste yours). It means the request worked.
- **Response headers:** `Content-Type`, `Content-Length`, `Server` (paste yours). They describe what the server sent back.
- **Body:** The HTML of the page.

## TLS lines (the `*` lines)
The handshake happens before the request, because it's HTTPS. That's why you see certificate and TLS details first.

## Request vs response
- **Request:** What the client sends: method, URL, headers (and a body for POST).
- **Response:** What the server sends back: status code, headers, body.

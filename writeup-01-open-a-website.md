<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/666ebdc2-adb1-42c4-8e83-5ff95f6880c9" /><img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/a81c4b8f-1537-4139-8af1-a26349f9b104" /><img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/0414d1e7-c48f-44d9-aa44-cc2a78bd35cd" /># Writeup #1: What happens when I open a website?

## Goal
Understand what happens on the network when a browser opens a website, by capturing the traffic in Wireshark.

## What I did
1. Started a Wireshark capture on my main network interface (eth0).
2. Visited a few websites in the browser.
3. Stopped the capture and applied the `dns` display filter.
4. Applied the `tcp` filter and looked for the connection setup.
5. Visited `http://neverssl.com` and applied the `http` filter to see unencrypted traffic.

## Stage 1: DNS lookup
The browser asks a DNS server for the IP address of a domain. My capture shows a query (for example `fonts.gstatic.com`) and a response with its IP. DNS runs over UDP, on port 53.

### Screenshot: DNS lookup


## Stage 2: TCP 3-way handshake
Before any page data is sent, the browser connects to the server's IP.
- **SYN:** My machine asks to connect.
- **SYN-ACK:** The server agrees.
- **ACK:** My machine confirms, and the connection is open.

### Screenshot: TCP handshake



## Stage 3: HTTP request and response
The browser sends a GET request and the server replies with a status code (like 200 OK) and the page. On a plain HTTP site, I could read this in Wireshark. With HTTPS, this part is encrypted.

### Screenshot: HTTP request and response


## Why it works this way
Computers talk by IP address, not names, so DNS turns the name into an IP. TCP needs the handshake so both sides know the other is ready to send data reliably. Encryption (HTTPS) is added on top so others on the network can't read the content.

## Security takeaway
Anyone who can capture traffic can see who I'm talking to (DNS queries, IPs), even when the content is encrypted. On a plain HTTP site, they can also read the content, including any login details.

## Fix / how to protect against this
- Use HTTPS everywhere, and have sites redirect HTTP to HTTPS (HSTS).
- Use encrypted DNS (DNS over HTTPS) so lookups aren't visible.
- Avoid logging in on unencrypted sites or networks.

# Day 2: Networking Basics

## Networking
Networking is connecting devices so they can share data.

**Example:** When I open a website, my laptop finds the server using its IP
address, connects to a port, and uses TCP to transfer the data.

## IP Address
- **What it is:** A number that identifies a device on a network.
- **Example:** 192.168.1.5 (a private IP inside a home network)
- **Security use:** It tells us which machine we are using.

## Port
- **What it is:** A number that identifies a service on a device.
- **Example:** 80 = HTTP, 443 = HTTPS, 22 = SSH
- **Security use:** An open port is a service an attacker can probe.

## TCP vs UDP
- **TCP:** Makes a connection first and ensures data arrives in order. Used for websites.(Ensures no data is lost. Example: While downloading a game ,not a single byte should be lost)
- **UDP:** Sends without a connection or delivery guarantee, so it is faster. Used for video calls and games.(Example: Used in discord as even if some voice is not transmitted , its ok)

## TCP 3-Way Handshake
`SYN → SYN-ACK → ACK`
1. **SYN:** The client asks to connect.
2. **SYN-ACK:** The server agrees and acknowledges the request.
3. **ACK:** The client confirms, and the connection is ready.

## Commands
| Command | What it does | Example | 
|---|---|---|
| ping | Checks if a server is reachable, Look for the IP address, time= and packet loss | ping -c 4 example.com |
| traceroute | Shows the path to a server | traceroute example.com |
| nslookup | finds the IP address behind a domain name | nslookup example.com |
| curl -v | Shows a web request and response. Shows, Connected to (IP and port 443), lines starting with > (request) and < (server's reply, such as status 200) | curl -v https://example.com |

## What i saw:

└─$ ping -c 4 example.com
PING example.com (2606:4700:90d5:72db:f242:0:ef6b:ff98) 56 data bytes

--- example.com ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3062ms

**Note:** 100% packet loss here does not mean example.com was down, because `curl` reached it over IPv4. Ping used IPv6, which may not be working on my VM's network. To check: `ping -4 -c 4 example.com`


─$ traceroute example.com   
traceroute to example.com (2606:4700:8395:72db:f2c5:0:ef6b:ff98), 30 hops max, 80 byte packets
 1  * * *
 2  * * *
 3  * * *
 4  * * *
 (It continues till 30)


└─$ nslookup example.com  
Server:         10.102.194.174
Address:        10.102.194.174#53

Non-authoritative answer:
Name:   example.com
Address: 172.66.147.243
Name:   example.com
Address: 104.20.23.154
Name:   example.com
Address: 2606:4700:90d5:72db:f2c5:4de:ef6b:ff98


Server:         10.102.194.174
Address:        10.102.194.174#53

Non-authoritative answer:
Name:   google.com
Address: 142.250.143.138
Name:   google.com
Address: 142.250.143.102
Name:   google.com
Address: 142.250.143.139
Name:   google.com
Address: 142.250.143.113
Name:   google.com
Address: 142.250.143.100
Name:   google.com
Address: 142.250.143.101
Name:   google.com
Address: 2404:6800:4000:1017::66
Name:   google.com
Address: 2404:6800:4000:1017::8b
Name:   google.com
Address: 2404:6800:4000:1017::71
Name:   google.com
Address: 2404:6800:4000:1017::65


─$ curl -v https://example.com
* Host example.com:443 was resolved.
* IPv6: 2606:4700:83b5:72db:f29e:ff:ef6b:ff98
* IPv4: 104.20.23.154, 172.66.147.243
*   Trying [2606:4700:83b5:72db:f29e:ff:ef6b:ff98]:443...
*   Trying 104.20.23.154:443...
* ALPN: curl offers h2,http/1.1
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* SSL Trust Anchors:
*   CAfile: /etc/ssl/certs/ca-certificates.crt
*   CApath: /etc/ssl/certs
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* TLSv1.3 (IN), TLS change cipher, Change cipher spec (1):
* TLSv1.3 (IN), TLS handshake, Encrypted Extensions (8):
* TLSv1.3 (IN), TLS handshake, Certificate (11):
* TLSv1.3 (IN), TLS handshake, CERT verify (15):
* TLSv1.3 (IN), TLS handshake, Finished (20):
* TLSv1.3 (OUT), TLS change cipher, Change cipher spec (1):
* TLSv1.3 (OUT), TLS handshake, Finished (20):
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519MLKEM768 / id-ecPublicKey
* ALPN: server accepted h2
* Server certificate:
*   subject: CN=example.com
*   start date: Nov 24 23:48:34 2026 GMT
*   expire date: Feb 22 23:53:08 2027 GMT
*   issuer: C=US; O=SSL Corporation; CN=Cloudflare TLS Issuing ECC CA 3
*   Certificate level 0: Public key type EC/prime256v1 (256/128 Bits/secBits), signed using ecdsa-with-SHA256
*   Certificate level 1: Public key type EC/prime256v1 (256/128 Bits/secBits), signed using ecdsa-with-SHA384
*   Certificate level 2: Public key type EC/secp384r1 (384/192 Bits/secBits), signed using ecdsa-with-SHA384
*   Certificate level 3: Public key type EC/secp384r1 (384/192 Bits/secBits), signed using ecdsa-with-SHA384
*   subjectAltName: "example.com" matches cert's "example.com"
* SSL certificate verified via OpenSSL.
* Established connection to example.com (104.20.23.154 port 443) from 10.102.194.192 port 52782 
* using HTTP/2
* [HTTP/2] [1] OPENED stream for https://example.com/
* [HTTP/2] [1] [:method: GET]
* [HTTP/2] [1] [:scheme: https]
* [HTTP/2] [1] [:authority: example.com]
* [HTTP/2] [1] [:path: /]
* [HTTP/2] [1] [user-agent: curl/8.18.0]
* [HTTP/2] [1] [accept: */*]
> GET / HTTP/2
> Host: example.com
> User-Agent: curl/8.18.0
> Accept: */*
> 
* Request completely sent off
* TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
* TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
< HTTP/2 200 
< date: Sat, 12 Dec 2026 19:32:29 GMT
< content-type: text/html; charset=utf-8
< server: cloudflare
< last-modified: Thu, 10 Dec 2026 21:00:20 GMT
< allow: GET, HEAD
< accept-ranges: bytes
< age: 4709
< cf-cache-status: HIT
< cf-ray: a68f27c189115013-BOM
< alt-svc: h3=":443"; ma=86400
< 
<!doctype html><html lang=en><head><meta charset=utf-8><link rel=icon href=data:,><meta name=viewport content="width=device-width,initial-scale=1"><title>Example Domain</title><style>html{color-scheme:light dark;background:light-dark(#eee,#222)}body{font:16px/1.6 system-ui,sans-serif;max-width:26em;margin:auto;padding:25vh 2em 2em;text-align:center}</style></head><body><p>This domain is for use in documentation examples without needing permission. This is not a service; avoid relying on it for testing and monitoring purposes.</p><script src=/s.js></script></body></html>
* Connection #0 to host example.com:443 left intact

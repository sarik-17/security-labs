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

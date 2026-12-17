# Day 4: Wireshark (Theory)

- **Packet capturing:** Recording the data packets that go in and out of a network interface so you can inspect them later.
- **Packet:** A small chunk of data sent over a network. It has a header (source, destination, protocol) and a payload (the actual data).
- **Wireshark:** A tool that captures packets and shows them in a readable way, broken down layer by layer.
- **Network interface:** The connection Wireshark listens on, like `eth0` (wired) or `wlan0` (Wi-Fi).
- **Capture filter vs display filter:** A capture filter decides what gets recorded. A display filter (like `dns` or `tcp`) only hides or shows packets that are already captured.
- **`dns` filter:** Shows DNS queries and responses, where the browser asks "what is the IP of this domain?".
- **`tcp` filter:** Shows all TCP packets, including connection setup, data and closing.
- **TCP 3-way handshake:** How a TCP connection starts. **SYN:** the client asks to connect. **SYN-ACK:** the server agrees. **ACK:** the client confirms, and the connection is open.
- **`tcp.flags.syn == 1`:** Shows only packets with the SYN flag set, so you see the SYN and SYN-ACK but not the final ACK.
- **Why it matters for security:** If traffic is unencrypted (plain HTTP), anyone capturing it can read it. HTTPS hides the content, but you can still see who is talking to whom.


# Writeup #1: What happens when I open a website?

## Goal
Understand what happens on the network when a browser opens a website, by capturing the traffic in Wireshark.

## What I did
1. Started a Wireshark capture on my main network interface.
2. Visited a few websites in the browser and ran `ping example.com`.
3. Stopped the capture and applied the `dns` display filter.
4. Applied the `tcp` filter and looked for the connection setup.
5. Used `tcp.flags.syn == 1` to jump to the start of connections.
6. Saved a screenshot of the handshake: ![TCP handshake](tcp-handshake.png)

## What happens when I open a website
- **DNS lookup:** The browser first asks a DNS server for the IP address of the domain. In Wireshark, the `dns` filter shows the query and the response with the IP.
- **TCP 3-way handshake:** The browser connects to that IP. **SYN:** my machine asks to connect. **SYN-ACK:** the server agrees. **ACK:** my machine confirms, and the connection is open.
- **TLS handshake (HTTPS):** The browser and server agree on encryption before any page data is sent.
- **HTTP request and response:** The browser sends a GET request, and the server replies with a status code (like 200 OK) and the page content. With HTTPS this part is encrypted, so Wireshark shows only unreadable data.

## Why it works this way
Computers talk by IP address, not names, so DNS turns the name into an IP. TCP needs the handshake so both sides know the other is ready and can send data reliably. Encryption is added on top so others on the network can't read the content.

## Security takeaway
Anyone who can capture traffic can see **who** I'm talking to (DNS queries, IPs) even when the content is encrypted. If a site uses plain HTTP, they can also read the content, including any login details.

## Fix / how to protect against this
- Use HTTPS everywhere, and websites should redirect HTTP to HTTPS (HSTS).
- Use encrypted DNS (DNS over HTTPS) so lookups aren't visible.
- Avoid logging in on unencrypted networks or sites.

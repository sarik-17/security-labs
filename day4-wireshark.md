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

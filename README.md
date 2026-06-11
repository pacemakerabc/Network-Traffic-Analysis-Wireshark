# Network Traffic Analysis and Protocol Investigation using Wireshark

## Objective

To capture and analyze live network traffic using Wireshark and gain practical understanding of common network protocols used in modern communications.

## Tools Used

- Wireshark
- Windows 11
- Command Prompt
- Web Browser

## Protocols Investigated

- DNS
- ICMP
- TCP
- TLS/HTTPS
- HTTP

---

## Methodology

### 1. Traffic Capture

Captured live network traffic while:

- Browsing websites (GitHub, Google, TryHackMe)
- Performing DNS lookups
- Sending ICMP ping requests
- Establishing HTTPS connections

---

### 2. DNS Analysis

Observed DNS query and response packets.

Example:

Domain:
github.com

Resolved IP:
20.207.73.82

This demonstrated how DNS converts human-readable domain names into IP addresses.

---

### 3. ICMP Analysis

Generated ICMP Echo Request and Echo Reply packets using ping.

Findings:

- Successful network connectivity
- Average response time around 35 ms

---

### 4. TLS Handshake Analysis

Examined TLS Client Hello and Server Hello messages.

Observed:

- TLS 1.2 communication
- Cipher suite negotiation
- Server certificate exchange

This demonstrated how secure HTTPS sessions are established.

---

### 5. Endpoint Analysis

Identified top communicating hosts.

Observed:

- Local Host: 172.16.0.49
- Multiple external HTTPS servers on Port 443

This provided visibility into active network connections.

---

### 6. Protocol Hierarchy Analysis

Major traffic categories:

- TCP
- TLS
- QUIC
- DNS
- ICMP

Most traffic was encrypted web communication.

---

## Findings

- Successful DNS resolution was observed.
- Secure TLS handshakes were established.
- ICMP traffic verified network connectivity.
- Majority of traffic was HTTPS/TLS encrypted.
- No suspicious or malicious traffic was detected.
- Traffic patterns represented normal web browsing activity.

## Conclusion

This project provided hands-on experience in packet analysis, protocol investigation, encrypted traffic inspection, and network monitoring using Wireshark. The exercise simulated basic network traffic analysis activities commonly performed by Security Operations Center (SOC) analysts.

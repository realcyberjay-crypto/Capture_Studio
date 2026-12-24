# Capture Studio

Offline packet capture reader for network and security engineers. Open a `.pcap` or `.pcapng` file in the browser and see what went wrong. The file is read in the page and never leaves your computer.

**Live:** https://realcyberjay-crypto.github.io/Capture_Studio/

## What it reads
- **Files:** pcap (µs and ns) and pcapng from Wireshark, tcpdump `-w`, firewall capture exports and IP phones
- **Links:** Ethernet (802.1Q / QinQ VLAN tags), Linux cooked "any" (v1 and v2), raw IP, BSD loopback
- **Network:** IPv4, IPv6 (extension headers, fragments), ARP, IPv6 neighbour discovery, ICMP / ICMPv6
- **Transport:** TCP (flags, sequence, window, MSS / window scale), UDP
- **Applications:** DHCP / BOOTP (and DHCPv6 message types), DNS (queries, answers, NXDomain / ServFail / Refused, no reply), SIP (requests, responses, SDP) and RTP
- **Text:** tcpdump, FortiGate sniffer, Palo Alto view-pcap, Check Point fw monitor, ASA / FTD show capture and IOS-XE buffer brief can also be pasted

## What it tells you
- **Overview:** one verdict across every protocol (the most serious problem first), where the problem is, a plain-English "What's in this capture" summary, what to do next, and a copyable summary
- **DHCP:** each client's exchange (Discover → Offer → Request → ACK, even when the transaction ID changes), the address, gateway, DNS and lease it got, relay (giaddr), and problems: no offer (missing relay / no server), NAK, Decline (IP conflict), request not answered, offer ignored, two servers answering (rogue DHCP), missing gateway or DNS options
- **Broadcast and multicast** (DHCP, mDNS, SSDP, NetBIOS, LLMNR…) are listed separately and never flagged as "no reply"
- **Conversations:** every TCP / UDP flow with its result (SYN with no answer, refused, reset, ICMP rejected, one-way, retransmissions, zero window) and a packet ladder per flow
- **SIP calls:** each dialog's result (answered, busy, 4xx/5xx with the meaning, no response, 200 OK without ACK), call flow ladder, SDP offer / answer, private IPs in SDP behind NAT, hold, and RTP per direction with lost packets (one-way audio)
- **DNS:** each lookup with server, answer or error, retries and response time
- **Hosts:** IPs with MAC vendor (HSRP / VRRP virtual MACs recognised), TTLs and ports contacted
- **Packets:** key packets or the full timeline with gaps marked

## Use
Open `index.html` (or the live page), drop a capture, or click **Try the sample**. Up to 300,000 packets are analysed per file.

Part of **CyberJay Field Notes**. Companion to the [Where Am I Field Toolkit](https://realcyberjay-crypto.github.io/Where_Am_I_Field_Toolkit/).

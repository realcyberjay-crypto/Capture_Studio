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
A left-hand menu lists every analysis; the ones found in the capture light up with a count and a red / amber dot.

- **Overview:** one verdict across every protocol (most serious first), where the problem is, a plain-English "What's in this capture", all findings grouped by area, copyable summary
- **Slowness:** for every TCP connection, where the time goes (DNS lookup, connection retries, TCP round trip, TLS handshake, server response) as a bar, plus retransmissions / packet loss, zero window (which side), and DNS delays such as a dead first DNS server or slow AAAA lookups
- **Paths & MTU:** MSS per connection (1460 / PPPoE / tunnel clamping), different MSS to the same server (multiple paths, load balancers, SD-WAN), TTL by source (ECMP, route change, asymmetric routing), several gateway MACs, MTU black holes, fragmentation-needed ICMP, IP fragments, one-direction flows
- **Conversations:** every TCP / UDP flow with its result and a packet ladder
- **DNS:** each lookup with server, answer or error, retries and time
- **DHCP:** each client's exchange (even when the transaction ID changes), address / gateway / DNS / lease / relay, no offer, NAK, Decline, rogue second server, missing options
- **TLS & certificates:** SNI, versions, ClientHello → ServerHello timing, cipher, ALPN, handshake time; reset / closed / unanswered ClientHello (SNI filtering, large post-quantum ClientHello and MTU), alerts with their meaning and who sent them; certificate chain (TLS 1.2): expired, not yet valid, name mismatch, self-signed, missing intermediate, SHA-1, SSL-inspection issuer; OCSP / CRL checks that fail, are slow or cannot resolve
- **HTTP (clear text):** requests and answers, status codes, response time, proxy authentication
- **BGP:** session setup (no answer, refused, TCP MD5 on one side), OPEN parameters (AS incl. 4-byte, hold time, router ID, address families), NOTIFICATION codes explained, keepalive gaps vs hold time, updates and prefixes, resets without NOTIFICATION
- **QUIC / HTTP3:** QUIC connections and UDP 443 that gets no answer (blocked QUIC, fallback delay)
- **SMB:** dialect, signing, SMB1 use, NT status errors explained (logon failure, access denied, bad share name, locked / expired / disabled accounts, trust failures), slow replies, chatty-over-latency estimate
- **Kerberos:** KRB-ERROR codes explained (pre-auth failed, unknown SPN with the SPN name, clock skew with both times, etype not supported, revoked account, wrong key), unanswered KDCs
- **LDAP:** bind and search results with AD sub-codes (52e, 775, 532…), signing required, clear-text simple binds, slow searches
- **RADIUS:** Access-Reject with the Reply-Message, unanswered requests (shared secret / unknown NAS), slow answers
- **IKE / IPsec:** IKEv1 / IKEv2 negotiations, NO_PROPOSAL_CHOSEN, INVALID_KE, AUTHENTICATION_FAILED, TS_UNACCEPTABLE, no answer from the peer, IKE_AUTH lost to fragmentation, restarts after IKE_AUTH, NAT-T
- **ICMP & ping:** ping loss and RTT per target, routing loops (same packet with falling TTL), redirects, unreachables by type, traceroutes
- **NTP:** unanswered requests, unsynchronised servers, Kiss-o'-Death, time offset vs the capture clock
- **SIP & RTP:** each call's result, call flow, SDP, NAT / private IPs, one-way audio and RTP loss
- **Hosts / Packets:** IPs with MAC vendor, TTL, ports; key packets or the full timeline
- **Wireshark filters:** display filters built from this capture's addresses, names and problems, ready to copy

## Use
Open `index.html` (or the live page), drop a capture, or click **Try the sample**. Up to 300,000 packets are analysed per file.

Part of **CyberJay Field Notes**. Companion to the [Where Am I Field Toolkit](https://realcyberjay-crypto.github.io/Where_Am_I_Field_Toolkit/).

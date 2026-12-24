---
name: pcap-triage
description: Turns a packet capture (pcap or pcapng) into a network engineer's diagnosis with tshark and capinfos - capture summary, top conversations, TCP handshakes, retransmissions, zero windows, resets and who sent them, MSS and window scaling, MTU and fragmentation, asymmetric flows, DNS, DHCP, ARP and TLS timings - and says which side of the capture point the problem is on and what to capture next. Use when a user says "analyze this pcap", "why is this connection slow", "TCP retransmissions", "who sent the RST", "Wireshark capture", or shares a .pcap/.pcapng file.
---

# PCAP triage

Use on a packet capture to find where and why traffic fails or is slow. Captures often hold credentials, cookies and personal data: never paste payloads, credentials, tokens or full URLs with query strings into the answer; cite frame numbers and field names instead.

## Inputs (ask for anything missing)

- The capture file, and where it was taken (client host, server host, a switch SPAN/TAP, firewall), with which tool.
- The symptom (cannot connect, slow transfer, intermittent drops, TLS error), the client and server IPs/ports, and the time window.

## Steps

1. **Summary and capture quality**
   ```sh
   capinfos f.pcapng                         # duration, packet count, data rate, snaplen, interfaces
   tshark -r f.pcapng -q -z io,stat,1        # packets/bytes per second
   tshark -r f.pcapng -q -z conv,tcp         # TCP conversations (top talkers by bytes)
   tshark -r f.pcapng -q -z conv,udp
   tshark -r f.pcapng -q -z expert           # Wireshark expert info summary
   ```
   Capture loss: `tshark -r f.pcapng -Y "tcp.analysis.ack_lost_segment || tcp.analysis.lost_segment" | wc -l` (ACKs for data never seen often mean the capture dropped it, not the network). A small snaplen truncates payloads: note it.
2. **Focus on the flow**: `-Y "ip.addr==A && ip.addr==B && tcp.port==P"`; list streams with `-T fields -e tcp.stream`. Follow one: `tshark -r f.pcapng -q -z follow,tcp,ascii,<stream>` only for headers and only internally; do not copy payloads into the answer.
3. **TCP checks**
   - Handshake: SYN, SYN-ACK, ACK present; time SYN to SYN-ACK is the network plus server RTT at this capture point (`-Y "tcp.flags.syn==1" -T fields -e frame.number -e frame.time_relative -e ip.src -e tcp.flags`). Repeated SYNs with no SYN-ACK: filtered, unreachable or server not listening.
   - Retransmissions: `-Y "tcp.analysis.retransmission || tcp.analysis.fast_retransmission"`; count per direction. Duplicate ACKs (`tcp.analysis.duplicate_ack`) point to loss downstream of the capture point toward the receiver.
   - Window problems: `tcp.analysis.zero_window`, `tcp.analysis.window_full` (receiver or application slow, not the network).
   - Resets: `-Y "tcp.flags.reset==1" -T fields -e frame.number -e ip.src -e ip.dst -e ip.ttl`. Compare the RST's IP TTL with the peer's normal TTL: a different TTL suggests a middlebox (firewall, load balancer, IPS) sent it.
   - MSS and window scaling on SYNs: `-e tcp.options.mss_val -e tcp.options.wscale.shift`; missing window scaling on one side or an MSS too high for the path.
   - RTT: `-T fields -e tcp.analysis.ack_rtt` statistics; bandwidth-delay product vs window size for slow bulk transfers.
4. **MTU and fragmentation**
   - ICMP fragmentation needed: `-Y "icmp.type==3 && icmp.code==4"` (IPv4) or `icmpv6.type==2` (Packet Too Big). Large packets with DF set and no response, followed by retransmissions of full-size segments: PMTUD black hole.
   - Fragments: `-Y "ip.flags.mf==1 || ip.frag_offset>0"`; frames larger than the expected MTU (`frame.len > 1514` without jumbo frames suggests offload artefacts on the capturing host; TSO/GRO makes captures on hosts show huge segments).
5. **Asymmetry**: a TCP conversation with packets in one direction only (`conv,tcp` showing zero frames one way), or seeing SYN-ACK without the SYN: the return path bypasses the capture point.
6. **Other protocols when present**
   - DNS: `-Y dns -T fields -e frame.number -e dns.qry.name -e dns.flags.rcode -e dns.time`; slow (`dns.time` > 0.1 s), SERVFAIL/NXDOMAIN, or no response (`dns.flags.response==0` without a match).
   - DHCP: DISCOVER/OFFER/REQUEST/ACK sequence and timing (`-Y dhcp` or `bootp` in older versions).
   - ARP: unanswered requests, duplicate IP (`arp.duplicate-address-detected`), gratuitous ARP storms.
   - TLS: ClientHello to ServerHello time, alerts (`tls.alert_message.desc`), versions and SNI (`tls.handshake.extensions_server_name`; an SNI is a hostname, fine to cite).
7. **Locate the problem** relative to the capture point: loss seen as retransmissions with original packets visible means loss after the capture point; retransmissions without the original means loss before it. Say which side, and name a second capture point that would confirm (e.g. "capture on the server NIC at the same time and compare frame by frame using IP ID or TCP sequence numbers").

## Output

```
Capture: <file>, <duration>, <packets>, taken at <point>, snaplen <n>, capture loss <none / signs>
Flow(s) examined: <client:port -> server:port, stream ids>

Timeline of key frames:
| Frame | Time (rel) | Src -> Dst | Event |

Findings:
| Check | Result | Evidence (frames, counts) |

Likely cause: <one paragraph, with evidence>
Problem location: <before / after the capture point, which side>
Next step to confirm: <second capture point or test, e.g. ping -M do -s 1472 for PMTU>
```

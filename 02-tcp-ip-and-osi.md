# TCP/IP and the OSI model

## Recall

IP gets a packet to the right machine. TCP or UDP gets it to the right program, using a port number.

| | TCP | UDP |
|---|---|---|
| Connection | Yes, set up first | No |
| Lost data | Sent again | Not noticed |
| Order | Kept | Not guaranteed |
| Cost | More overhead | Very little |
| Used by | HTTP/1.1, HTTP/2, SSH, databases | DNS, video calls, games, HTTP/3 (through QUIC) |

The three-way handshake opens a TCP connection:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (can we talk?)
    S->>C: SYN, ACK (yes, can you hear me?)
    C->>S: ACK (yes)
    Note over C,S: Connection is open
```

Closing normally takes four messages, because each side sends its own FIN and gets an ACK. RST ends a connection at once.

| OSI layer | Data unit | Examples | TCP/IP model |
|---|---|---|---|
| 7 Application | Data | HTTP, DNS, SSH | Application |
| 6 Presentation | Data | Encoding, encryption | Application |
| 5 Session | Data | Sessions | Application |
| 4 Transport | Segment (TCP), datagram (UDP) | TCP, UDP, ports | Transport |
| 3 Network | Packet | IP, ICMP, routers | Internet |
| 2 Data link | Frame | Ethernet, MAC addresses, switches | Link |
| 1 Physical | Bits | Cables, radio | Link |

From layer 1 up: Please Do Not Throw Sausage Pizza Away. In practice people say "layer 4" for ports and "layer 7" for HTTP, and rarely mention 5 and 6.

A connection is identified by five things: protocol, source IP, source port, destination IP, destination port. That is how one server port can serve thousands of clients.

| Port range | Name |
|---|---|
| 0 to 1023 | Well known. Normally needs root on Linux |
| 1024 to 49151 | Registered |
| 49152 to 65535 | Dynamic. Linux uses 32768 to 60999 by default for outgoing connections |

| Port | Service | Port | Service |
|---|---|---|---|
| 22 | SSH | 3306 | MySQL |
| 25 | SMTP | 5432 | PostgreSQL |
| 53 | DNS | 6379 | Redis |
| 80 | HTTP | 6443 | Kubernetes API |
| 443 | HTTPS | 27017 | MongoDB |

| Connection state | Meaning |
|---|---|
| LISTEN | Waiting for connections |
| SYN-SENT | Sent a SYN, no answer yet. Often a firewall |
| ESTABLISHED | Open |
| TIME-WAIT | Closed here, kept for a short while for late packets. Normal |
| CLOSE-WAIT | The other side closed, this program has not. Many of these point to a bug in the program |

### ARP: from IP address to MAC address

On one network, frames are delivered by MAC address, so a machine must first find out which MAC address belongs to an IP. It asks everyone, "Who has 192.168.1.20?", and the owner answers. The answer is kept in the ARP table for a short time.

If the target is in another subnet, the machine asks for the MAC address of its default gateway instead. So on a trip through several routers the MAC addresses change at every hop, while the IP addresses stay the same (unless NAT changes them).

IPv6 does the same job with Neighbor Discovery instead of ARP.

## Commands

```bash
ss -tlnp                          # TCP ports being listened on, with the process
ss -tan                           # all TCP connections and their states
ss -s                             # totals
nc -zv host 443                   # does this port accept a connection?
nc -l 9000                        # listen on a port, for testing
traceroute host                   # routers on the way (tracert on Windows)
tcpdump -ni any port 443          # watch packets
ip neigh                          # ARP table: IP, MAC address, state (arp -a on Windows and macOS)
tcpdump -ni eth0 arp              # watch ARP questions and answers
```

## Gotchas

- "Connection refused" means you reached the machine and it said no. "Timed out" means nothing answered. See [firewalls](08-firewalls.md).
- A TCP and a UDP service can both use port 53, because the protocol is part of the address.
- `ping` uses ICMP, which has no ports. It tells you nothing about whether a service is up.
- DNS mostly uses UDP, but switches to TCP for large answers. A firewall that allows only UDP 53 causes failures that come and go.
- `FAILED` or `INCOMPLETE` in `ip neigh` means nobody answered: the machine is off, on another network, or the address is wrong. "No route to host" for a machine in your own subnet is often this.
- Two machines with the same IP both answer ARP, so connections work and break at random.
- A small `ping` works but large transfers hang: suspect an MTU problem, common with VPNs.

## Lab

Watch a real handshake:

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y iproute2 netcat-openbsd tcpdump
tcpdump -ni lo -c 6 tcp port 9000 2>/dev/null > /tmp/cap.txt &
nc -l 9000 > /dev/null &
sleep 1
ss -tlnp                              # nc is in LISTEN
echo hello | nc -N 127.0.0.1 9000
sleep 1
cat /tmp/cap.txt                      # [S], [S.], [.] is the handshake
nc -zv 127.0.0.1 9001                 # nothing listens here: refused

ip r                                  # the default gateway
ip neigh                              # and its MAC address, found with ARP
```

In `tcpdump`, `S` is SYN, `.` is ACK, `P` is data being pushed and `F` is FIN.

## Quiz

<details><summary>1. Why does the handshake need three steps?</summary>

Each side has to tell the other its starting sequence number and know that it arrived. Two messages would confirm only one direction.
</details>

<details><summary>2. When would you choose UDP?</summary>

When a late packet is worse than a lost one, such as voice or games, or for one small question and answer, such as DNS.
</details>

<details><summary>3. At which layers do a switch, a router and an HTTP load balancer work?</summary>

2, 3 and 7.
</details>

<details><summary>4. How can thousands of users connect to port 443 on one server?</summary>

Each connection differs in client IP or client port, so the five values together are still unique.
</details>

<details><summary>5. A server has thousands of connections in CLOSE-WAIT. What does it mean?</summary>

The clients hung up but the application never closed its side. Look for a connection leak in the code.
</details>

<details><summary>6. What happens when you open https://example.com in a browser?</summary>

DNS turns the name into an IP, TCP connects to port 443, TLS checks the certificate and agrees on keys, the browser sends an HTTP request, and the server responds. With HTTP/3, QUIC over UDP replaces the TCP and TLS steps.
</details>

<details><summary>7. What is ARP for?</summary>

It finds the MAC address that belongs to an IP address on the same network. For addresses outside the subnet, the machine looks up its gateway's MAC address.
</details>

---

[Previous: IP addressing](01-ip-addressing.md) · [Home](README.md) · [Next: DNS](03-dns.md)

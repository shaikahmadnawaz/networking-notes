# IP addressing and subnetting

## Recall

- An IP address identifies a network interface, so one machine can have several.
- IPv4 is 32 bits, written as four numbers from 0 to 255. IPv6 is 128 bits, written in hex, for example `2001:db8::1`.
- An address has a network part and a host part. The number after the slash (CIDR notation) says how many bits belong to the network.
- Machines in the same subnet talk to each other directly. Everything else goes through a router, the default gateway.
- NAT lets many private addresses share one public address.

| Private range | CIDR | Often seen in |
|---|---|---|
| 10.0.0.0 to 10.255.255.255 | `10.0.0.0/8` | Cloud networks, offices |
| 172.16.0.0 to 172.31.255.255 | `172.16.0.0/12` | Docker, AWS default VPC |
| 192.168.0.0 to 192.168.255.255 | `192.168.0.0/16` | Home routers |

| Special address | Meaning |
|---|---|
| `127.0.0.1`, `::1` | This machine (loopback) |
| `0.0.0.0` | When listening: every IPv4 interface |
| `0.0.0.0/0` | In routes and firewall rules: any IPv4 address |
| `169.254.0.0/16` | Link-local. On a PC it usually means DHCP failed |
| `169.254.169.254` | Instance metadata on AWS, Azure and GCP |

| CIDR | Mask | Addresses | Usable hosts |
|---|---|---|---|
| /32 | 255.255.255.255 | 1 | a single host |
| /30 | 255.255.255.252 | 4 | 2 |
| /29 | 255.255.255.248 | 8 | 6 |
| /28 | 255.255.255.240 | 16 | 14 |
| /27 | 255.255.255.224 | 32 | 30 |
| /26 | 255.255.255.192 | 64 | 62 |
| /25 | 255.255.255.128 | 128 | 126 |
| /24 | 255.255.255.0 | 256 | 254 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |

The number of addresses is 2^(32 - prefix). Two are not usable for hosts: the first is the network address and the last is the broadcast address.

### Subnetting without a calculator

Take `192.168.1.130/26`.

1. Block size is 256 minus the last mask number: 256 - 192 = 64.
2. Subnets start at multiples of 64: 0, 64, 128, 192.
3. 130 falls in the block that starts at 128, so the network is `192.168.1.128`.
4. The next block starts at 192, so the broadcast address is `192.168.1.191`.
5. Hosts are everything between: `.129` to `.190`.

## Commands

```bash
ip a                              # addresses on this machine
ip r                              # routes, "default via" is the gateway
ip route get 8.8.8.8              # which route and source address would be used
curl -4 ifconfig.me               # your public address, as a website sees it
ipcalc 192.168.1.130/26           # check your subnet maths
```

On Windows use `ipconfig`. On macOS use `ifconfig` or `ipconfig getifaddr en0`.

## Gotchas

- A smaller number after the slash means a bigger network. A /16 is larger than a /24.
- 172.16.0.0/12 stops at 172.31. An address like 172.32.0.1 is public.
- Two networks you want to connect by VPN or VPC peering must not overlap. Plan the ranges before you build.
- Cloud providers keep some addresses for themselves. AWS reserves 5 in every subnet, so a /28 gives you 11, not 14.
- Address classes (A, B, C) are history. CIDR replaced them in 1993, though interviewers still ask.

## Lab

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y iproute2 ipcalc
ip a
ip r
ip route get 8.8.8.8
ipcalc 192.168.1.130/26
ipcalc 10.0.0.0/24 26              # split a /24 into /26 blocks
```

Look at your container's own address in `ip a`. Work out its network and broadcast addresses by hand, then check with `ipcalc`.

## Subnetting practice

Do these on paper first.

<details><summary>1. Network, broadcast and host range of 192.168.1.130/26</summary>

Network `192.168.1.128`, broadcast `192.168.1.191`, hosts `.129` to `.190`.
</details>

<details><summary>2. Network, broadcast and number of hosts for 10.0.5.77/28</summary>

Block size 16. Network `10.0.5.64`, broadcast `10.0.5.79`, 14 hosts.
</details>

<details><summary>3. Smallest subnet that fits 50 hosts</summary>

/26, with 62 usable. A /27 has only 30.
</details>

<details><summary>4. Split 10.0.0.0/24 into four equal subnets</summary>

`10.0.0.0/26`, `10.0.0.64/26`, `10.0.0.128/26`, `10.0.0.192/26`.
</details>

<details><summary>5. Mask and number of addresses for a /20</summary>

`255.255.240.0`, 4,096 addresses.
</details>

<details><summary>6. Are 10.0.1.200 and 10.0.2.10 in the same /23? In the same /22?</summary>

Not in the same /23: one is in `10.0.0.0/23`, the other in `10.0.2.0/23`. Both are in `10.0.0.0/22`.
</details>

<details><summary>7. Do 10.0.0.0/16 and 10.0.128.0/20 overlap?</summary>

Yes. The /16 covers all of 10.0.x.x, which includes the /20.
</details>

<details><summary>8. One route that covers 192.168.4.0/24 through 192.168.7.0/24</summary>

`192.168.4.0/22`. Combining routes like this is called aggregation or supernetting.
</details>

## Quiz

<details><summary>1. What is the difference between a public and a private IP?</summary>

A public IP is unique and routable on the internet. A private IP comes from the reserved ranges, can be reused in any network, and needs NAT to reach the internet.
</details>

<details><summary>2. What does /24 mean?</summary>

The first 24 bits identify the network and the remaining 8 identify hosts. That gives 256 addresses, 254 of them usable.
</details>

<details><summary>3. How does a machine decide whether to use the gateway?</summary>

It compares the destination with its own subnet. If the destination is inside, it sends directly. If not, it follows its routing table, which usually ends in the default gateway.
</details>

<details><summary>4. A laptop has the address 169.254.10.5. What happened?</summary>

It probably got no answer from a DHCP server and gave itself a link-local address. Check the cable, Wi-Fi or DHCP server.
</details>

<details><summary>5. Why was IPv6 needed?</summary>

IPv4 has about 4.3 billion addresses, which ran out. IPv6 has 2^128, enough that NAT is not needed to save addresses.
</details>

---

[Home](README.md) · [Next: TCP/IP and OSI](02-tcp-ip-and-osi.md)

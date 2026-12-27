# Networking Notes

Networking notes for DevOps work and interviews, from IP addresses to Kubernetes and the cloud.

Each topic starts with a short summary, then the commands, the mistakes people usually make, a lab you can paste into a container, and a quiz with the answers hidden.

## How to revise

If networking is new to you, go through 01 to 12 in order and run every lab. Topics 1 to 4 matter most, because everything after them builds on those.

If you already know it, start with the quizzes and read the notes only for the questions you got wrong. Do the [subnetting practice](01-ip-addressing.md#subnetting-practice) on paper every time. It is quick to forget.

With five minutes left before an interview, read the [cheatsheet](cheatsheet.md).

## Topics

| # | Topic | Covers |
|---|---|---|
| | Basics | |
| 01 | [IP addressing](01-ip-addressing.md) | Private and public IPs, CIDR, subnetting with practice |
| 02 | [TCP/IP and OSI](02-tcp-ip-and-osi.md) | TCP and UDP, handshake, ports, layers, ARP |
| 03 | [DNS](03-dns.md) | Records, how a lookup works, TTL, caching |
| | Web traffic | |
| 04 | [HTTP and HTTPS](04-http-and-https.md) | Methods, status codes, headers, TLS, CORS |
| 05 | [Proxies](05-proxies.md) | Forward and reverse, Nginx, forwarded headers |
| 06 | [Load balancing](06-load-balancing.md) | Layer 4 and 7, algorithms, health checks |
| 07 | [CDN](07-cdn.md) | Edge caching, cache headers, purging |
| | Security | |
| 08 | [Firewalls](08-firewalls.md) | Security groups, ACLs, ufw, iptables |
| 09 | [VPN and tunneling](09-vpn-and-tunneling.md) | WireGuard, IPsec, SSH tunnels |
| | Containers | |
| 10 | [Docker networking](10-docker-networking.md) | Bridges, ports, name lookup, isolation |
| 11 | [Kubernetes networking](11-kubernetes-networking.md) | Pods, Services, Ingress, network policies, CNI |
| | Cloud | |
| 12 | [Cloud networking](12-cloud-networking.md) | VPCs, public and private subnets, NAT gateways, peering |

For Linux itself, see [linux-notes](https://github.com/shaikahmadnawaz/linux-notes). For containers, see [docker-notes](https://github.com/shaikahmadnawaz/docker-notes).

## Lab machine

You need [Docker](https://docs.docker.com/get-started/get-docker/) on Windows, macOS or Linux. Most labs run as root in an Ubuntu container that is deleted when you type `exit`. Start a new one for each lab:

```bash
docker run -it --rm ubuntu:24.04 bash
```

Labs 08, 10, 11 and 12 start differently, and each page tells you how.

## Contributing

Found a mistake or have a better quiz question? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credit

Most of the topic list comes from [iam-veeramalla/a-to-z-of-networking](https://github.com/iam-veeramalla/a-to-z-of-networking) by Abhishek Veeramalla. The text, labs and quizzes in this repo are not copied from it.

## License

[MIT](LICENSE)

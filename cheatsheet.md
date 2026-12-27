# Networking cheatsheet

Each heading links to the full notes.

### [Subnets](01-ip-addressing.md)

| /30 | /29 | /28 | /27 | /26 | /25 | /24 | /23 | /22 | /20 | /16 |
|---|---|---|---|---|---|---|---|---|---|---|
| 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 1024 | 4096 | 65536 |

Block size = 256 minus the last mask number. Usable hosts = addresses minus 2 (minus 5 on AWS).

Private: `10.0.0.0/8` · `172.16.0.0/12` · `192.168.0.0/16`

### [Layers and ports](02-tcp-ip-and-osi.md)

7 HTTP, DNS · 4 TCP, UDP · 3 IP, routers · 2 MAC, switches

22 SSH · 53 DNS · 80 HTTP · 443 HTTPS · 3306 MySQL · 5432 PostgreSQL · 6379 Redis · 6443 Kubernetes API

Handshake: SYN, SYN-ACK, ACK

ARP finds the MAC address for an IP in your subnet, or the gateway's for anything else: `ip neigh`

### [DNS](03-dns.md)

A = IPv4 · AAAA = IPv6 · CNAME = alias · MX = mail · TXT = verification · NS = name servers · PTR = reverse

```bash
dig +short example.com
dig @1.1.1.1 example.com          # ask another resolver
dig +trace example.com            # follow it from the root
getent hosts example.com          # what programs see
```

### [HTTP](04-http-and-https.md)

401 not logged in · 403 not allowed · 404 not found · 429 too many · 500 app failed · 502 bad answer from the app · 503 no server available · 504 app too slow

```bash
curl -v https://host
curl -sI https://host             # headers only
curl --resolve app.com:443:10.0.0.5 https://app.com
openssl s_client -connect host:443 -servername host </dev/null | openssl x509 -noout -dates
```

### [Proxies](05-proxies.md), [load balancing](06-load-balancing.md) and [CDN](07-cdn.md)

Forward proxy works for clients, reverse proxy for servers. Layer 4 sees ports, layer 7 sees HTTP.

```bash
nginx -t && nginx -s reload
curl -sI https://host/app.js | grep -iE 'cache|age'
```

`no-cache` = check first · `no-store` = never keep · `s-maxage` = CDN only

### [Firewalls](08-firewalls.md)

Refused = reached it, nothing listening or rejected · Timed out = dropped, or wrong address

Security group: stateful, allow only. Network ACL: stateless, allow and deny.

### [Tunnels](09-vpn-and-tunneling.md)

```bash
ssh -N -L 5433:db.internal:5432 user@bastion     # reach a private port
ssh -N -R 9000:localhost:3000 user@server        # expose a local port
ssh -J user@bastion user@10.0.1.5                # jump host
wg show                                          # is there a recent handshake?
```

### [Docker](10-docker-networking.md)

`-p host:container` · names work only on networks you create · `localhost` is the container itself

```bash
docker network create app
docker network inspect app
docker run --rm -it --network container:web nicolaka/netshoot
```

### [Kubernetes](11-kubernetes-networking.md)

ClusterIP inside · NodePort on every node · LoadBalancer outside · Ingress for HTTP routing

`service.namespace.svc.cluster.local`

```bash
kubectl get svc,endpointslices,ingress
kubectl port-forward svc/web 8080:80
kubectl run tmp --rm -it --image=busybox --restart=Never -- sh
```

### [Cloud](12-cloud-networking.md)

Public subnet = route to an internet gateway · Private = route to a NAT gateway · The NAT gateway sits in a public subnet

Reachable from outside needs: public IP, route, security group, network ACL. The most specific route wins. Peering is not transitive.

### When something does not connect

1. Does the name resolve? `dig +short host`
2. Is there a route? `ip route get IP`
3. Is the port open? `nc -zv host 443`
4. Is the app listening, and on `0.0.0.0`? `ss -tlnp`
5. Does it answer properly? `curl -v https://host`
6. Still stuck? Watch the packets: `tcpdump -ni any port 443`

---

[Home](README.md)

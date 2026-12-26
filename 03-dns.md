# DNS

## Recall

DNS turns names into addresses. It is a tree of servers, and each level only knows who to ask next.

What happens when nothing is cached:

```mermaid
sequenceDiagram
    participant Y as Your machine
    participant R as Resolver
    participant Root as Root server
    participant T as .com server
    participant A as example.com's server
    Y->>R: Address of www.example.com?
    R->>Root: Who handles .com?
    Root-->>R: Ask the .com server
    R->>T: Who handles example.com?
    T-->>R: Ask example.com's server
    R->>A: What is www.example.com?
    A-->>R: 203.0.113.10
    R-->>Y: 203.0.113.10 (cached for its TTL)
```

Your machine asks one recursive question ("find me the answer"). The resolver then makes several iterative ones ("who should I ask next?"). The server that holds the real records is the authoritative server.

| Record | Holds | Example use |
|---|---|---|
| A | IPv4 address | `example.com` to `203.0.113.10` |
| AAAA | IPv6 address | |
| CNAME | Another name | `www` to `example.com` |
| MX | Mail servers, lowest number tried first | |
| TXT | Free text | Domain verification, SPF, DKIM |
| NS | Name servers for the domain | |
| SOA | Settings for the zone | Includes how long "not found" is cached |
| PTR | IP back to name (reverse lookup) | Mail server checks |
| SRV | Host and port of a service | Service discovery |
| CAA | Which authorities may issue certificates | |

TTL is how many seconds an answer may be cached. Caches sit in the browser, the operating system and the resolver.

Private DNS answers only inside a network, for example a Route 53 private zone or Kubernetes' CoreDNS. That is how services find each other by name.

## Commands

```bash
dig example.com                   # full answer, with TTL
dig +short example.com            # only the answer
dig example.com MX                # one record type
dig @8.8.8.8 example.com          # ask a particular resolver
dig +trace example.com            # follow the tree from the root
dig -x 8.8.8.8                    # reverse lookup
getent hosts example.com          # what programs get, including /etc/hosts
nslookup example.com              # also works on Windows
```

| Clear the local cache | |
|---|---|
| Linux with systemd | `resolvectl flush-caches` |
| macOS | `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` |
| Windows | `ipconfig /flushdns` |

| Status in `dig` | Meaning |
|---|---|
| NOERROR with no answer | The name exists but has no record of that type |
| NXDOMAIN | The name does not exist |
| SERVFAIL | The resolver could not get a valid answer. Can be broken DNSSEC |
| REFUSED | The server will not answer you |

## Gotchas

- "DNS propagation" is mostly old answers waiting for their TTL to run out, so you cannot speed it up from your side.
- Before moving a site, lower the TTL (for example to 60) at least one old TTL in advance. Raise it again afterwards.
- "Not found" is cached too. If you look a name up before creating it, you may have to wait.
- A CNAME cannot sit at the root of a domain (`example.com`) next to its NS and SOA records. Providers offer ALIAS or flattening for this.
- `dig` skips `/etc/hosts`, but your browser and most programs do not.
- `getent hosts` shows IPv6 addresses first if there are any. Use `getent ahostsv4` for IPv4.
- Some programs cache an address for as long as they run. After a DNS change they need a restart.

## Lab

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y dnsutils
dig example.com                       # find the TTL in the answer line
sleep 3
dig example.com                       # a cached answer counts down
dig +short google.com MX
dig +short www.github.com             # a CNAME, then addresses
dig +noall +comments no-such-name-12345.com | grep status
dig @1.1.1.1 +trace example.com | grep -E 'IN[[:space:]]+NS' | head
echo "10.9.9.9 example.com" >> /etc/hosts
getent ahostsv4 example.com           # your fake entry
dig +short example.com                # the real one
```

## Quiz

<details><summary>1. What is the difference between an A record and a CNAME?</summary>

An A record points a name to an IPv4 address. A CNAME points a name to another name, which is then looked up.
</details>

<details><summary>2. You changed a record but some users still see the old site. Why?</summary>

Their resolver or computer has the old answer cached until the TTL ends. Check the authoritative server with `dig @ns1.yourprovider.com yourname` to confirm the change itself is right.
</details>

<details><summary>3. What is the difference between a recursive resolver and an authoritative server?</summary>

The resolver finds answers for clients and caches them. The authoritative server holds the actual records for a domain.
</details>

<details><summary>4. How can DNS be used for a blue-green deployment?</summary>

Run both versions and change the record from the old one to the new. It is simple, but cached answers mean the switch, and any rollback, is gradual. A load balancer switches faster.
</details>

<details><summary>5. A name works with dig but the application cannot resolve it. What do you check?</summary>

`getent hosts name`, then `/etc/hosts`, `/etc/resolv.conf` and `/etc/nsswitch.conf`. In a container, check its own copies of those files, not the host's.
</details>

<details><summary>6. What is DNS cache poisoning?</summary>

An attacker gets a false answer into a resolver's cache, so users are sent to the wrong address. DNSSEC lets resolvers detect it, because the records are signed.
</details>

---

[Previous: TCP/IP and OSI](02-tcp-ip-and-osi.md) · [Home](README.md) · [Next: HTTP and HTTPS](04-http-and-https.md)

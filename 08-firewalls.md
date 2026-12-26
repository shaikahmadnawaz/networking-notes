# Firewalls and security groups

## Recall

A firewall allows or blocks traffic by rules: direction, protocol, port, and source or destination. The usual policy is to block everything coming in, then allow only what is needed.

- Inbound (ingress) is traffic coming to you. Outbound (egress) is traffic you start.
- A stateful firewall remembers connections, so replies are allowed automatically. A stateless one needs a rule for each direction.

| | AWS security group | AWS network ACL |
|---|---|---|
| Attached to | An instance's network interface | A subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and deny |
| Order | All rules are considered | Lowest number first, first match wins |

A typical three-tier setup, where each tier accepts traffic only from the one before it:

| Tier | Allows in | From |
|---|---|---|
| Load balancer | 443 | Anywhere |
| App | 8080 | The load balancer's security group |
| Database | 5432 | The app's security group |

Using a group as the source instead of an IP means new servers are covered automatically.

```mermaid
flowchart LR
    I((Internet)) -- 443 --> LB[Load balancer]
    LB -- 8080 --> App[App servers]
    App -- 5432 --> DB[(Database)]
    I -. blocked .-> App
    I -. blocked .-> DB
```

| Term | Meaning |
|---|---|
| Bastion, jump host | The one machine you SSH through to reach private ones |
| DMZ | A separate network for servers that face the internet |
| Segmentation | Splitting networks so that one break-in does not reach everything |
| WAF | A firewall that reads HTTP and blocks attacks such as SQL injection |

## Commands

```bash
# ufw (Ubuntu)
ufw allow 22/tcp                  # before enabling, or you lock yourself out
ufw default deny incoming
ufw default allow outgoing
ufw allow 443/tcp
ufw allow from 10.0.0.0/16 to any port 5432 proto tcp
ufw enable
ufw status numbered
ufw delete 3

# iptables
iptables -L -n -v --line-numbers
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -P INPUT DROP            # default policy, set this last

# firewalld (RHEL)
firewall-cmd --permanent --add-service=https && firewall-cmd --reload

# AWS
aws ec2 describe-security-groups --group-ids sg-123
aws ec2 authorize-security-group-ingress --group-id sg-123 --protocol tcp --port 443 --cidr 0.0.0.0/0
```

## Gotchas

- **Allow SSH before you turn a firewall on.** Otherwise your remote session is the first thing it blocks.
- In iptables the first matching rule wins, so an ALLOW placed after a DROP does nothing. `-A` adds to the end, `-I` to the start.
- iptables rules are lost at reboot unless you save them, for example with `iptables-persistent`.
- Ports published by Docker bypass ufw, because Docker writes its own rules. Publish to `127.0.0.1` if the port should not be public.
- Network ACLs are stateless, so you must also allow the replies out on ports 1024 to 65535.
- Never open 22, 3389 or a database port to `0.0.0.0/0`. Scanners find it quickly.
- IPv6 has its own rules. A port closed for IPv4 can be open for IPv6.

## Lab

Changing firewall rules needs one extra permission, so start the container like this:

```bash
docker run -it --rm --cap-add NET_ADMIN ubuntu:24.04 bash
```

The rules apply only inside the container.

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y iptables curl python3
python3 -m http.server 8000 >/dev/null 2>&1 &
sleep 1
curl -s -m 3 -o /dev/null -w '%{http_code}\n' localhost:8000        # 200

iptables -A INPUT -p tcp --dport 8000 -j DROP
curl -sS -m 3 localhost:8000                    # times out: no reply at all

iptables -F INPUT
iptables -A INPUT -p tcp --dport 8000 -j REJECT --reject-with tcp-reset
curl -sS -m 3 localhost:8000                    # refused at once

iptables -A INPUT -p tcp --dport 8000 -j ACCEPT
curl -sS -m 3 localhost:8000                    # still refused: the first match wins
iptables -L INPUT -n -v --line-numbers          # see which rule counted packets
iptables -D INPUT 1
curl -s -m 3 -o /dev/null -w '%{http_code}\n' localhost:8000        # 200 again
```

## Quiz

<details><summary>1. What is the difference between "connection refused" and "timed out"?</summary>

Refused: the machine answered with a reset, so you reached it but nothing is listening there or a rule rejects it. Timed out: no answer, usually a firewall dropping packets, a wrong address or a missing route.
</details>

<details><summary>2. What is the difference between stateful and stateless?</summary>

A stateful firewall tracks connections and lets replies through. A stateless one judges every packet alone, so replies need their own rule.
</details>

<details><summary>3. What is the difference between a security group and a network ACL?</summary>

A security group protects an instance, is stateful and has only allow rules. A network ACL protects a subnet, is stateless, and can also deny.
</details>

<details><summary>4. You cannot reach a new cloud server on port 443. What do you check?</summary>

On the server: is the app listening on `0.0.0.0:443` (`ss -tlnp`), and does the local firewall allow it. Then the security group, the network ACL, the route table, and whether it has a public IP.
</details>

<details><summary>5. How do you block one abusive IP address in AWS?</summary>

A security group cannot deny, so use a network ACL deny rule, or a WAF rule if the traffic comes through a load balancer or CDN.
</details>

<details><summary>6. Why limit outbound traffic too?</summary>

If a server is broken into, it makes it harder to send data out or download more tools.
</details>

---

[Previous: CDN](07-cdn.md) · [Home](README.md) · [Next: VPN and tunneling](09-vpn-and-tunneling.md)

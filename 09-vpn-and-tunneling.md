# VPN and tunneling

## Recall

A tunnel carries one kind of traffic inside another. A VPN is a tunnel that is encrypted and makes a remote machine or network act as if it were local.

A tunnel does not have to be encrypted. GRE and VXLAN, for example, only wrap packets.

| Type | Connects | Example |
|---|---|---|
| Remote access | One person to a network | Working from home |
| Site-to-site | Two networks | Office to AWS |

| Protocol | Remember it as |
|---|---|
| WireGuard | New, small, fast. UDP only, uses key pairs |
| OpenVPN | Old and flexible. Can run on TCP 443, which gets through most firewalls |
| IPsec | The standard for site-to-site, built into routers and clouds. UDP 500 and 4500 |

- Full tunnel sends everything through the VPN. Split tunnel sends only traffic for the private network, and the rest goes out normally.
- IPsec has two modes. Tunnel mode wraps the whole packet and is used between networks. Transport mode protects only the content, between two hosts.
- Wrapping adds bytes, so the MTU inside a tunnel is smaller. WireGuard normally uses 1420 instead of 1500.

### SSH tunnels

For reaching one port you often need only SSH:

| Option | Does | Typical use |
|---|---|---|
| `-L` local | A port on your machine leads to the remote side | Reach a private database |
| `-R` remote | A port on the server leads back to you | Show your local app to someone |
| `-D` dynamic | Makes a SOCKS proxy on your machine | Browse as if from the server |

```mermaid
flowchart LR
    subgraph laptop [Your laptop]
        C[psql] --> P[localhost:5433]
    end
    subgraph private [Private network]
        B[Bastion] --> D[(db.internal:5432)]
    end
    P == encrypted SSH ==> B
```

## Commands

```bash
# localhost:5433 now reaches the private database through the bastion
ssh -N -L 5433:db.internal:5432 user@bastion

# port 9000 on the server reaches port 3000 on your machine
ssh -N -R 9000:localhost:3000 user@server

# SOCKS proxy, then use it
ssh -N -D 1080 user@server
curl --socks5-hostname localhost:1080 http://intranet.local

ssh -J user@bastion user@10.0.1.5       # log in through a jump host
```

A WireGuard client, `/etc/wireguard/wg0.conf`:

```ini
[Interface]
PrivateKey = <client private key>
Address    = 10.8.0.2/24

[Peer]
PublicKey  = <server public key>
Endpoint   = vpn.example.com:51820
AllowedIPs = 10.8.0.0/24, 10.0.0.0/16    # 0.0.0.0/0 would send everything
PersistentKeepalive = 25
```

```bash
wg genkey | tee private.key | wg pubkey > public.key
wg-quick up wg0
wg show                                  # "latest handshake" tells you if it works
ip route get 10.0.1.5                    # does this go through wg0?
```

## Gotchas

- WireGuard gives no error when something is wrong. If `wg show` has no recent handshake, check the keys, the endpoint and that UDP 51820 is open.
- Connected but nothing loads: check `AllowedIPs`, IP forwarding on the server (`sysctl net.ipv4.ip_forward`), NAT, and DNS.
- Small requests work but big ones hang: the MTU is too large. Try 1380.
- Networks on both ends must not use the same range. `192.168.1.0/24` at home and at the office will clash.
- In `-L 5433:db.internal:5432`, the name `db.internal` is looked up on the bastion, not on your machine.
- A remote forward listens only on the server's own localhost unless `GatewayPorts` is enabled there.
- `ssh -f` can go to the background before a remote forward is ready, or even if it failed. Add `-o ExitOnForwardFailure=yes` and it waits, and stops with an error if the port cannot be opened.
- A VPN moves your trust to whoever runs it. They can see what your internet provider would have seen.
- On AWS, Session Manager can replace a bastion, so you do not need to open port 22 at all.

## Lab

This container plays both your laptop and the server. The "private" web app listens only on localhost, the way an internal service would.

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y --no-install-recommends openssh-server openssh-client curl python3
mkdir -p /run/sshd ~/.ssh && /usr/sbin/sshd
ssh-keygen -q -t ed25519 -N '' -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
ssh-keyscan -H localhost >> ~/.ssh/known_hosts 2>/dev/null

mkdir /tmp/web && echo "private app" > /tmp/web/index.html
python3 -m http.server 8000 --bind 127.0.0.1 -d /tmp/web >/dev/null 2>&1 &
sleep 1

ssh -f -N -L 5000:127.0.0.1:8000 root@localhost
curl -s localhost:5000                                    # local forward
ssh -f -N -o ExitOnForwardFailure=yes -R 6000:127.0.0.1:8000 root@localhost
curl -s localhost:6000                                    # remote forward
ssh -f -N -D 1080 root@localhost
curl -s --socks5-hostname localhost:1080 http://127.0.0.1:8000     # through SOCKS
```

## Quiz

<details><summary>1. What is the difference between a tunnel and a VPN?</summary>

A tunnel wraps traffic inside other traffic, encrypted or not. A VPN uses an encrypted tunnel, plus routing, to join machines into one private network.
</details>

<details><summary>2. How do you connect to a private RDS database from your laptop?</summary>

`ssh -N -L 5433:<rds-endpoint>:5432 user@bastion`, then point your client at `localhost:5433`. The database's security group must allow the bastion.
</details>

<details><summary>3. What is split tunneling, and what is the risk?</summary>

Only private traffic goes through the VPN, which saves bandwidth. The risk is that the laptop is on the open internet and on the private network at the same time.
</details>

<details><summary>4. When would you choose Direct Connect over a site-to-site VPN?</summary>

When you need steady speed and latency or move a lot of data. It is a dedicated line, costs more and takes weeks to set up. It is not encrypted by default, so many run a VPN over it.
</details>

<details><summary>5. The VPN is connected but the private server does not answer. What do you check?</summary>

`ip route get <ip>` to see whether it uses the VPN, whether ranges overlap, whether the server side has a route back to VPN clients, and then the firewall or security group.
</details>

---

[Previous: Firewalls](08-firewalls.md) · [Home](README.md) · [Next: Docker networking](10-docker-networking.md)

# Docker networking

## Recall

Each container gets its own network namespace: its own interfaces, IP address, routes and ports. A virtual cable (veth pair) links it to a bridge on the host, which works like a switch.

```mermaid
flowchart LR
    subgraph host [Docker host]
        subgraph c1 [Container web]
            E1[eth0]
        end
        subgraph c2 [Container api]
            E2[eth0]
        end
        E1 -- veth pair --- BR[Bridge]
        E2 -- veth pair --- BR
        BR -- NAT --- N[Host network card]
    end
    N --- L((Network))
```

| Driver | What it does | Use it for |
|---|---|---|
| bridge | Private network on one host, the default | Almost everything |
| host | Shares the host's network, no isolation | Top speed, or very many ports |
| none | Only loopback | Jobs that need no network |
| overlay | Joins containers across hosts | Docker Swarm |
| macvlan | Gives the container its own address on your LAN | Old apps that expect to be a real machine |

The default bridge has no name lookup. On a network you create yourself, containers find each other by name through Docker's DNS server at `127.0.0.11`.

`-p 8080:80` means host port 8080 goes to container port 80. The host is on the left. Containers on the same network do not need `-p` to talk to each other.

Docker Compose creates a network for each project, and service names work as host names.

## Commands

```bash
docker network ls
docker network create app
docker network create --subnet 172.30.0.0/24 custom
docker network create --internal backend        # no access to the internet
docker network inspect app                      # who is connected, which IPs
docker network connect app web                  # add a running container
docker network disconnect app web
docker network prune                            # remove unused ones

docker run -d --name web --network app -p 8080:80 nginx:alpine
docker run -d -p 127.0.0.1:5432:5432 postgres   # reachable only from this machine
docker port web

# debug from inside a container's network, with tools it does not have
docker run --rm -it --network container:web nicolaka/netshoot
```

Compose, with the database kept away from the front end:

```yaml
services:
  proxy:
    image: nginx:alpine
    ports: ["8080:80"]
    networks: [front]
  api:
    image: my-api
    networks: [front, back]
  db:
    image: postgres:17
    networks: [back]
networks:
  front:
  back:
    internal: true
```

## Gotchas

- Inside a container, `localhost` is that container. To reach another container use its name. To reach your own machine use `host.docker.internal`, which on Linux needs `--add-host=host.docker.internal:host-gateway`.
- An app that listens on 127.0.0.1 inside a container cannot be reached, even with `-p`. It has to listen on 0.0.0.0.
- Between containers use the container's port, not the published one: `db:5432`, whatever the host port is.
- `-p 5432:5432` opens the port on every interface of the host and bypasses ufw. Add `127.0.0.1:` if only you need it.
- `EXPOSE` in a Dockerfile only documents the port. You still need `-p` to publish it.
- "Port is already allocated" means another container or program has it. Look with `docker ps` or `ss -tlnp`.
- Container IPs change when containers are recreated. Do not write them into config files.

## Lab

Run these on your own machine, not inside a container. They work the same in PowerShell and Bash.

```bash
docker network create lab
docker run -d --name lab-web --network lab nginx:alpine
docker run -d --name lab-old nginx:alpine

docker run --rm --network lab alpine wget -qO- http://lab-web
docker run --rm alpine wget -qO- -T 3 http://lab-old
docker run --rm --network lab alpine cat /etc/resolv.conf
docker run --rm --network lab alpine ip addr
docker run --rm --network none alpine ip addr
docker network inspect lab

docker rm -f lab-web lab-old
docker network rm lab
```

The first `wget` finds `lab-web` by name. The second fails with "bad address", because both containers are on the default bridge, which has no name lookup.

## Quiz

<details><summary>1. Why create your own network instead of using the default bridge?</summary>

Containers can find each other by name, and only the ones you attach can talk to each other.
</details>

<details><summary>2. The api container gets "connection refused" for localhost:5432, but the database container is running. Why?</summary>

`localhost` is the api container itself. Use the database container's name, `db:5432`, with both on the same network.
</details>

<details><summary>3. What happens to a packet sent to host port 8080 with -p 8080:80?</summary>

On Linux, an iptables rule changes the destination to the container's IP and port 80, then the packet crosses the bridge and the veth pair. Replies are changed back.
</details>

<details><summary>4. How do you keep a database unreachable from outside?</summary>

Do not publish its port. Put it on an internal network that only the api joins.
</details>

<details><summary>5. How do you debug the network of an image that has no shell?</summary>

Share its network namespace with a container that has tools: `docker run --rm -it --network container:<name> nicolaka/netshoot`.
</details>

---

[Previous: VPN and tunneling](09-vpn-and-tunneling.md) · [Home](README.md) · [Next: Kubernetes networking](11-kubernetes-networking.md)

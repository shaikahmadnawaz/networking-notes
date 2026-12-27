# Cloud networking

## Recall

A VPC is your own private network inside a cloud provider. You give it an address range, such as `10.0.0.0/16`, and cut it into subnets. The names here are from AWS, and the ideas are the same elsewhere.

What makes a subnet public or private is its route table:

| Subnet | Route for `0.0.0.0/0` | Used for |
|---|---|---|
| Public | Internet gateway | Load balancers, NAT gateways, bastions |
| Private | NAT gateway | App servers |
| Isolated | None | Databases |

```mermaid
flowchart LR
    I((Internet)) <--> IGW[Internet gateway]
    subgraph vpc [VPC 10.0.0.0/16]
        IGW <--> LB
        NAT --> IGW
        subgraph pub [Public subnet]
            LB[Load balancer]
            NAT[NAT gateway]
        end
        subgraph priv [Private subnet]
            App[App servers]
        end
        LB --> App
        App -- outgoing only --> NAT
    end
```

| Part | Does |
|---|---|
| Internet gateway | Connects the VPC to the internet, in both directions |
| NAT gateway | Lets private machines start connections to the internet. Nobody outside can start one to them |
| Route table | Says where traffic for each range goes. The most specific match wins |
| Elastic IP | A public address that stays yours until you release it |
| VPC endpoint | Reaches services such as S3 without going over the internet |

A machine needs four things to be reachable from the internet: a public IP, a route to the internet gateway, a security group that allows it, and a network ACL that allows it.

Ways to connect networks:

| Way | Use it for |
|---|---|
| VPC peering | Two VPCs. It is not transitive: A to B and B to C does not give A to C |
| Transit gateway | Many VPCs and offices through one hub |
| Site-to-site VPN | An office to the cloud, encrypted, over the internet |
| Direct Connect | An office to the cloud over a private line |

| AWS | Azure | Google Cloud |
|---|---|---|
| VPC, in one region | Virtual network, in one region | VPC network, global |
| Subnet, in one zone | Subnet, covers the region | Subnet, covers a region |
| Security group | Network security group | Firewall rules |
| NAT gateway | NAT gateway | Cloud NAT |

A common plan is one public and one private subnet in each of two or three zones, so that losing a zone does not take the app down.

## Commands

```bash
aws ec2 describe-vpcs --query 'Vpcs[].[VpcId,CidrBlock]' --output table
aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-123
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-123
aws ec2 describe-nat-gateways
aws ec2 describe-vpc-peering-connections

# from a server inside
ip r                              # only the VPC router. The cloud's own routes are not shown
curl -4 ifconfig.me               # from a private subnet this is the NAT gateway's address
```

## Gotchas

- A NAT gateway has to be in a public subnet. In a private one it has no way out itself.
- Peering needs routes on both sides and security groups that allow the traffic. Creating the connection alone does nothing.
- The ranges of peered networks must not overlap, and you cannot shrink or move a VPC later. Plan them all at the start.
- NAT gateways cost money per hour and per GB. Heavy S3 traffic from private subnets is cheaper through a gateway endpoint, which is free.
- With one NAT gateway for all zones, every private subnet loses the internet if that zone fails.
- A server does not see its own public IP. `ip a` shows only the private one, because the internet gateway translates it.
- Subnets with no route table of their own use the VPC's main one. If someone adds an internet route there, they all become public.
- Pods in Kubernetes on AWS usually take addresses from the subnet, so a small subnet runs out quickly.

## Lab

This builds a private subnet, a NAT gateway and an "internet" out of Linux network namespaces. The container itself is the router. Creating namespaces needs more rights than usual:

```bash
docker run -it --rm --privileged ubuntu:24.04 bash
```

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y iproute2 iptables iputils-ping curl python3 < /dev/null
sysctl -qw net.ipv4.ip_forward=1

ip netns add private ; ip netns add internet
ip link add r-priv type veth peer name eth0 netns private
ip link add r-inet type veth peer name eth0 netns internet
ip addr add 10.0.2.1/24 dev r-priv ; ip link set r-priv up
ip addr add 203.0.113.1/24 dev r-inet ; ip link set r-inet up
ip -n private addr add 10.0.2.10/24 dev eth0 ; ip -n private link set eth0 up
ip -n internet addr add 203.0.113.100/24 dev eth0 ; ip -n internet link set eth0 up
ip netns exec internet python3 -u -m http.server 80 > /tmp/web.log 2>&1 &
sleep 1

ip netns exec private ping -c 1 -W 2 10.0.2.1               # inside the subnet: works
ip netns exec private curl -sS -m 3 203.0.113.100           # no route: fails at once

ip -n private route add default via 10.0.2.1                # a default route
ip netns exec private curl -sS -m 3 203.0.113.100           # times out: no way back to 10.0.2.10

iptables -t nat -A POSTROUTING -s 10.0.2.0/24 -o r-inet -j MASQUERADE      # the NAT gateway
ip netns exec private curl -s -m 3 -o /dev/null -w '%{http_code}\n' 203.0.113.100     # 200
cat /tmp/web.log                                            # it saw 203.0.113.1, not 10.0.2.10

ip netns exec internet ping -c 1 -W 2 10.0.2.10             # from outside: unreachable
ip -n private neigh                                         # ARP: the router's MAC address
```

## Quiz

<details><summary>1. What makes a subnet public?</summary>

A route for `0.0.0.0/0` to an internet gateway. Its machines also need public IPs before anyone outside can reach them.
</details>

<details><summary>2. What is the difference between an internet gateway and a NAT gateway?</summary>

An internet gateway works in both directions for machines with a public IP. A NAT gateway lets machines without one go out, and nobody can start a connection back in.
</details>

<details><summary>3. A server in a private subnet cannot download updates. What do you check?</summary>

The subnet's route table has `0.0.0.0/0` to a NAT gateway, that NAT gateway is in a public subnet, and the security group and network ACL allow the traffic out and the replies back.
</details>

<details><summary>4. VPC A is peered with B, and B with C. Can A reach C?</summary>

No, peering is not transitive. Peer A with C directly, or use a transit gateway.
</details>

<details><summary>5. Where do you put the load balancer, the app and the database?</summary>

The load balancer in public subnets, the app in private ones with a NAT gateway for outgoing traffic, and the database in private subnets with no internet route. Use at least two zones for each.
</details>

<details><summary>6. A route table has 10.0.0.0/16 to local and 0.0.0.0/0 to the internet gateway. Where does traffic to 10.0.5.9 go?</summary>

It stays inside the VPC. Both routes match, and the more specific one (/16) wins.
</details>

---

[Previous: Kubernetes networking](11-kubernetes-networking.md) · [Home](README.md) · [Cheatsheet](cheatsheet.md)

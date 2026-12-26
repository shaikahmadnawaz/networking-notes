# Load balancing

## Recall

A load balancer is one address in front of several servers. It spreads the work, and it stops sending traffic to servers that fail.

```mermaid
flowchart LR
    U[Users] --> LB[Load balancer]
    LB --> A["Server A<br>healthy"]
    LB --> B["Server B<br>healthy"]
    LB -.-x C["Server C<br>failed its check,<br>gets no traffic"]
```

| | Layer 4 | Layer 7 |
|---|---|---|
| Sees | IPs and ports | Host, path, headers, cookies |
| Can route by | Connection | URL, host, header |
| TLS | Usually passes it through | Usually ends it here |
| Speed | Faster | A little slower, does more |
| AWS name | NLB | ALB |
| Use for | Databases, any TCP or UDP | Websites and APIs |

| Algorithm | Next request goes to | Good when |
|---|---|---|
| Round robin | The next server in turn | Servers and requests are alike |
| Weighted | Bigger servers more often | Server sizes differ, or a canary release |
| Least connections | The least busy server | Requests vary in length |
| IP hash | Always the same server for one IP | You need stickiness without cookies |
| Least response time | The quickest server | Speeds differ |
| Random | Any | Very many servers |

A health check asks each server "are you well?" every few seconds. After several failures the server is taken out, and after several successes it is put back.

| Check | Proves |
|---|---|
| TCP | Something is listening |
| HTTP | The application answers with the status you expect |

Sticky sessions send a user to the same server each time, usually with a cookie. Keeping sessions in a shared store such as Redis is better, because then any server can fail.

| Pattern | Meaning |
|---|---|
| Active-active | All servers take traffic |
| Active-passive | One waits until the other fails |
| Global | DNS or anycast sends users to a nearby region |

Common choices: Nginx, HAProxy and Envoy as software, and ALB/NLB, Azure Load Balancer or Google Cloud Load Balancing as a service. With auto scaling, new servers register themselves and get traffic once they pass the health check.

## Commands

```nginx
upstream app {
    zone app 64k;                         # workers share one view of the servers
    least_conn;                           # leave out for round robin
    server 10.0.0.11:8080 weight=2;
    server 10.0.0.12:8080 max_fails=3 fail_timeout=10s;
    server 10.0.0.13:8080 backup;         # used only when the others are down
}
server {
    listen 80;
    location / {
        proxy_pass http://app;
    }
}
```

```bash
nginx -t && nginx -s reload               # check the config, then load it
for i in $(seq 10); do curl -s http://lb/; done     # see who answers
aws elbv2 describe-target-health --target-group-arn ARN
```

## Gotchas

- The load balancer can be a single point of failure too. Run two, or use a managed one across zones.
- A health check that also tests the database can take every server out at once when the database is slow. Check only what that server itself is responsible for.
- With plain layer 7 balancing, the app sees the load balancer's IP. The real one is in `X-Forwarded-For`.
- Each Nginx worker keeps its own turn counter unless the upstream has a `zone`. Without it, a quick test can hit the same server several times in a row.
- Before stopping a server, let it finish its open requests. This is called connection draining.
- Long-lived connections (WebSockets, gRPC) stay where they first landed, so new servers get little traffic at layer 4.
- The remaining servers must be able to carry the load when one fails. Two servers at 70% cannot.

## Lab

Two backends and Nginx, all in one container:

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y nginx curl python3
mkdir /tmp/a /tmp/b && echo "server A" > /tmp/a/index.html && echo "server B" > /tmp/b/index.html
python3 -m http.server 9001 -d /tmp/a >/dev/null 2>&1 &
A=$!
python3 -m http.server 9002 -d /tmp/b >/dev/null 2>&1 &
B=$!
cat > /etc/nginx/conf.d/lb.conf <<'EOF'
upstream app { zone app 64k; server 127.0.0.1:9001; server 127.0.0.1:9002; }
server { listen 8080; location / { proxy_pass http://app; } }
EOF
nginx -t && nginx
sleep 1
for i in 1 2 3 4; do curl -s localhost:8080; done     # A and B take turns
kill $A ; sleep 1
for i in 1 2 3 4; do curl -s localhost:8080; done     # only B, and no errors
kill $B ; sleep 1
curl -sI localhost:8080 | head -1                     # 502: nobody left
```

## Quiz

<details><summary>1. What is the difference between layer 4 and layer 7 load balancing?</summary>

Layer 4 forwards connections by IP and port without reading them. Layer 7 understands HTTP, so it can route by path or host, end TLS and change headers.
</details>

<details><summary>2. When is least connections better than round robin?</summary>

When some requests take much longer than others. Round robin would keep sending work to a server that is still busy.
</details>

<details><summary>3. What is wrong with sticky sessions?</summary>

Load becomes uneven, and users lose their session when that server fails. Keep session data in a shared store instead.
</details>

<details><summary>4. All targets show as unhealthy, but the app works when you curl it on the server. Why?</summary>

Common reasons: the firewall or security group blocks the load balancer, the health check uses the wrong port or path, the path returns a redirect or 401, or the app listens only on 127.0.0.1.
</details>

<details><summary>5. How would you send 5% of users to a new version?</summary>

A canary release: give the new version a weight of 5 and the old one 95, watch the errors, then raise it step by step.
</details>

---

[Previous: Proxies](05-proxies.md) · [Home](README.md) · [Next: CDN](07-cdn.md)

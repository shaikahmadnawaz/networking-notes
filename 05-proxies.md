# Proxies

## Recall

A proxy sits in the middle, takes a request and makes it again on someone's behalf. A forward proxy does this for clients, a reverse proxy for servers.

```mermaid
flowchart LR
    subgraph office [Your company]
        U1[Laptop] --> F[Forward proxy]
        U2[Laptop] --> F
    end
    subgraph site [The website]
        R[Reverse proxy] --> A1[App 1]
        R --> A2[App 2]
    end
    F --> I((Internet)) --> R
```

| | Forward proxy | Reverse proxy |
|---|---|---|
| Works for | Clients | Servers |
| Hides | The client from the server | The servers from the client |
| Set up by | The user or their company | Whoever runs the site |
| Used for | Filtering, logging, controlled internet access | TLS, routing, caching, load balancing |
| Examples | Squid | Nginx, HAProxy, Envoy, Traefik, Cloudflare |

- A transparent proxy catches traffic without the client being configured for it. An explicit one is set in the client.
- A SOCKS proxy forwards any TCP connection without understanding it. An HTTP proxy understands HTTP.
- TLS termination means the reverse proxy handles HTTPS and may talk plain HTTP to the app behind it.
- An API gateway is a reverse proxy with extras such as authentication and rate limits.

The app behind a proxy sees the proxy's address, so the proxy passes the original details in headers:

| Header | Holds |
|---|---|
| `X-Forwarded-For` | Client IP, then each proxy on the way |
| `X-Real-IP` | Client IP only |
| `X-Forwarded-Proto` | `http` or `https`, as the client used it |
| `Host` | The name the client asked for |

## Commands

A reverse proxy in Nginx with the settings most sites need:

```nginx
server {
    listen 443 ssl;
    server_name example.com;
    ssl_certificate     /etc/ssl/example.crt;
    ssl_certificate_key /etc/ssl/example.key;

    server_tokens off;                      # do not show the nginx version
    client_max_body_size 20m;               # default is 1m, bigger uploads get 413

    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    location /api/ {
        proxy_pass http://127.0.0.1:8000/;  # the last slash removes /api from the path
        proxy_read_timeout 60s;             # slower than this gives a 504
    }

    location /ws/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;             # these three lines are for WebSockets
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host       $host;
    }
}
```

```bash
nginx -t                                    # check the config first
nginx -s reload                             # apply it without dropping connections
tail -f /var/log/nginx/error.log            # the reason behind a 502 is here

# using a forward proxy
curl -x http://proxy.corp:3128 https://example.com
export http_proxy=http://proxy.corp:3128 https_proxy=http://proxy.corp:3128
export no_proxy=localhost,127.0.0.1,.corp
```

To limit each client to 10 requests a second, with short bursts allowed:

```nginx
limit_req_zone $binary_remote_addr zone=perip:10m rate=10r/s;   # outside server { }
limit_req zone=perip burst=20 nodelay;                          # inside location { }
limit_req_status 429;                                           # the default is 503
```

## Gotchas

- The slash at the end of `proxy_pass` changes the path the app receives. With it, `/api/users` arrives as `/users`. Without it, as `/api/users`.
- If a `location` has any `proxy_set_header` of its own, it stops inheriting the ones above it. Repeat them there.
- Clients can send their own `X-Forwarded-For`. Trust only the part your own proxy added.
- If the app does not know the original request was HTTPS, it may redirect to HTTPS forever. Pass `X-Forwarded-Proto`.
- 502 with "connection refused" in the log means the app is down or on another port. In Docker, `localhost` inside the proxy container is the proxy itself.
- Behind a corporate proxy, tools such as Docker and Git need their own proxy settings.

## Lab

Nginx in front of a small app that prints what it receives:

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y nginx curl python3
cat > /tmp/app.py <<'EOF'
from http.server import BaseHTTPRequestHandler, HTTPServer
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        body = f"path {self.path}\n" + "".join(f"{k}: {v}\n" for k, v in self.headers.items())
        self.send_response(200); self.end_headers(); self.wfile.write(body.encode())
    def log_message(self, *a): pass
HTTPServer(("127.0.0.1", 8000), H).serve_forever()
EOF
python3 /tmp/app.py &
APP=$!
cat > /etc/nginx/conf.d/proxy.conf <<'EOF'
server {
    listen 8080;
    location /plain/ { proxy_pass http://127.0.0.1:8000; }
    location /api/ {
        proxy_pass http://127.0.0.1:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF
nginx -t && nginx
sleep 1
curl -s localhost:8080/plain/users            # full path, and Host is the backend's
curl -s localhost:8080/api/users              # path is cut, headers are passed on
curl -s -H 'X-Forwarded-For: 6.6.6.6' localhost:8080/api/users | grep Forwarded     # a faked entry comes first
kill $APP ; sleep 1
curl -sI localhost:8080/api/users | head -1   # 502
tail -1 /var/log/nginx/error.log              # and the reason
```

## Quiz

<details><summary>1. What is the difference between a forward and a reverse proxy?</summary>

A forward proxy acts for clients going out to the internet. A reverse proxy acts for servers receiving traffic.
</details>

<details><summary>2. Is a load balancer a reverse proxy?</summary>

A layer 7 load balancer is one, with several servers behind it. A reverse proxy is useful even with a single server, for TLS, caching and routing.
</details>

<details><summary>3. Every request in your app's log comes from the same IP. Why?</summary>

You are seeing the proxy's address. Have the proxy send `X-Forwarded-For`, and set the app to trust it only when it comes from that proxy.
</details>

<details><summary>4. Uploads over 1 MB fail with 413. Why?</summary>

Nginx's `client_max_body_size` is 1 MB by default. Raise it, and check whether the app has its own limit.
</details>

<details><summary>5. What is the difference between a proxy and a VPN?</summary>

A proxy handles the traffic of programs set to use it, and does not necessarily encrypt it. A VPN works at the network level, can carry all traffic from the machine, and encrypts it.
</details>

---

[Previous: HTTP and HTTPS](04-http-and-https.md) · [Home](README.md) · [Next: Load balancing](06-load-balancing.md)

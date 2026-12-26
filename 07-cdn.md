# CDN

## Recall

A CDN keeps copies of your content on servers around the world, so users get it from one nearby. Distance costs time: a round trip between India and the US takes around 200 ms, and loading a page needs several.

1. The user is sent to a nearby edge server, through DNS or anycast (many locations sharing one IP).
2. If the edge has a fresh copy, it answers. That is a cache hit.
3. If not, it fetches the content from your server (the origin), keeps a copy and answers. That is a miss.

```mermaid
sequenceDiagram
    participant U as Users nearby
    participant E as Nearby edge
    participant O as Your origin
    Note over U,E: First request
    U->>E: GET /app.js
    E->>O: Miss, so fetch it
    O-->>E: app.js
    E-->>U: app.js (slower)
    Note over U,E: Next request, from anyone nearby
    U->>E: GET /app.js
    E-->>U: app.js from the cache (fast)
```

| Good to cache | Do not cache in a shared cache |
|---|---|
| Images, CSS, JavaScript, fonts | Account pages, carts |
| Video and downloads | Responses that depend on who is logged in |
| Public pages that change rarely | Anything with private data |

Your origin decides with `Cache-Control`:

| Header | Use it for |
|---|---|
| `public, max-age=31536000, immutable` | Files with a version or hash in the name |
| `public, max-age=0, s-maxage=300` | Pages: the CDN keeps them 5 minutes, browsers check every time |
| `no-cache` | HTML that must be current |
| `private, no-store` | Personal data |

`max-age` is for everyone, `s-maxage` is only for shared caches such as a CDN.

Cache hit ratio is the share of requests answered without going to the origin. For static files aim for over 90%.

For private files such as paid videos, use signed URLs. The link carries a signature and an expiry time, and the CDN refuses it after that.

CDNs also absorb DDoS attacks, run a WAF, handle TLS, and compress or resize content. Common ones are Cloudflare, CloudFront, Fastly and Akamai.

## Commands

```bash
curl -sI https://example.com/app.js | grep -iE 'cache|age|etag'
```

| Response header | Tells you |
|---|---|
| `cf-cache-status: HIT` | Cloudflare had it |
| `x-cache: Hit from cloudfront` | CloudFront had it |
| `age: 120` | Seconds it has been in the cache |

```bash
# remove content from CloudFront's cache
aws cloudfront create-invalidation --distribution-id ID --paths '/index.html'
```

## Gotchas

- Change the file name instead of purging. `app.3f9a.js` is a new address, so nobody can get an old copy. Purging clears the CDN but not users' browsers.
- Caching a page that contains one user's data shows it to others. This is the most serious CDN mistake there is.
- Query strings and cookies can be part of the cache key. If `?utm_source=x` counts, every campaign link is a separate miss.
- If the origin's IP is public, attackers can go around the CDN. Allow only the CDN's addresses to reach it.
- CloudFront needs its certificate in `us-east-1`, wherever your servers are.
- The first visitor in each region gets a miss, so testing once tells you little. Request it twice.

## Lab

A small CDN edge, made with Nginx caching:

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y nginx curl python3
mkdir /tmp/origin && echo "version 1" > /tmp/origin/app.js
python3 -m http.server 9000 -d /tmp/origin >/dev/null 2>&1 &
ORIGIN=$!
cat > /etc/nginx/conf.d/cdn.conf <<'EOF'
proxy_cache_path /tmp/edge keys_zone=edge:1m;
server {
    listen 8080;
    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_cache edge;
        proxy_cache_valid 200 10s;
        proxy_cache_use_stale error timeout;
        add_header X-Cache $upstream_cache_status;
    }
}
EOF
nginx -t && nginx
sleep 1
curl -si localhost:8080/app.js | grep -E 'X-Cache|version'      # MISS
curl -si localhost:8080/app.js | grep -E 'X-Cache|version'      # HIT
echo "version 2" > /tmp/origin/app.js
curl -si localhost:8080/app.js | grep -E 'X-Cache|version'      # HIT, and still version 1
cp /tmp/origin/app.js /tmp/origin/app.v2.js
curl -si localhost:8080/app.v2.js | grep -E 'X-Cache|version'   # new name, new content
sleep 11
curl -si localhost:8080/app.js | grep -E 'X-Cache|version'      # EXPIRED, now version 2
kill $ORIGIN ; sleep 11
curl -si localhost:8080/app.js | grep -E 'X-Cache|version'      # STALE: origin is down, users are not
```

## Quiz

<details><summary>1. You deployed new CSS but users see the old one. What do you do?</summary>

Now: purge the file from the CDN, though browsers may keep their own copy. For good: put a hash in the file name and keep the HTML on a short cache time.
</details>

<details><summary>2. What is the difference between max-age and s-maxage?</summary>

`max-age` applies to browsers and shared caches. `s-maxage` overrides it for shared caches only.
</details>

<details><summary>3. The hit ratio is low. What do you look for?</summary>

Missing or short `Cache-Control`, `Set-Cookie` on static files, query strings or headers in the cache key, and content that is rarely requested.
</details>

<details><summary>4. How does a CDN send users to a nearby server?</summary>

Either DNS answers with a nearby address, or many locations announce the same IP (anycast) and internet routing picks the closest in network terms.
</details>

<details><summary>5. Can a CDN help content that cannot be cached?</summary>

Yes, somewhat. TLS is set up with the nearby edge, and the edge reuses connections to your origin. It also filters attacks.
</details>

---

[Previous: Load balancing](06-load-balancing.md) · [Home](README.md) · [Next: Firewalls](08-firewalls.md)

# HTTP and HTTPS

## Recall

A client sends a request, a server sends a response. HTTP is stateless: the server does not remember you between requests, so cookies or tokens carry your identity.

```text
GET /users/42 HTTP/1.1          HTTP/1.1 200 OK
Host: api.example.com           Content-Type: application/json
Authorization: Bearer ...       Cache-Control: max-age=60

                                {"id": 42}
```

| Method | For | Safe to repeat? |
|---|---|---|
| GET | Read | Yes |
| POST | Create, or trigger an action | No, may create two |
| PUT | Replace the whole thing | Yes |
| PATCH | Change part of it | Not guaranteed |
| DELETE | Remove | Yes |

"Safe to repeat" is called idempotent. It matters because clients and proxies retry.

| Code | Meaning | First thing to check |
|---|---|---|
| 200, 201, 204 | OK, created, OK with no body | |
| 301, 302 | Moved permanently, temporarily | |
| 304 | Not modified, use your cached copy | |
| 400 | Bad request | The body and headers you sent |
| 401 | Not logged in | Token missing or expired |
| 403 | Logged in but not allowed | Permissions, WAF |
| 404 | Not found | Path, routing rule |
| 429 | Too many requests | Rate limit |
| 500 | The application failed | Application logs |
| 502 | The proxy got a bad answer from the app | Is the app running, on the right port? |
| 503 | Unavailable | No healthy servers, or overloaded |
| 504 | The proxy gave up waiting for the app | Slow app or slow query |

| Version | What changed |
|---|---|
| HTTP/1.1 | Connections are reused, one response at a time on each |
| HTTP/2 | Many requests at once over one TCP connection, compressed headers |
| HTTP/3 | Runs on QUIC over UDP, so one lost packet does not hold up everything |

### HTTPS

HTTPS is HTTP inside TLS. TLS hides the content, detects changes, and proves you reached the right server.

1. The client says which TLS versions it supports and which name it wants (SNI).
2. The server sends its certificate, signed by a certificate authority (CA).
3. The client checks the name, the dates and that a CA it trusts signed it.
4. Both sides work out a shared key, and everything after that uses fast symmetric encryption.

### Headers worth knowing

| Header | Does |
|---|---|
| `Host` | Lets one server host many sites |
| `Authorization` | Carries credentials |
| `Cookie` / `Set-Cookie` | Session state |
| `Content-Type` | Format of the body |
| `Cache-Control` | `max-age=60` cache for a minute, `no-cache` check before reuse, `no-store` never keep |
| `ETag` / `If-None-Match` | "Has it changed?" The answer may be 304 with no body |
| `Strict-Transport-Security` | Tells browsers to use HTTPS only |

CORS is a browser rule. JavaScript from one origin (scheme, host and port) may read responses from another only if that server allows it with `Access-Control-Allow-Origin`. Before a request that could change something, the browser first sends an `OPTIONS` request (the preflight) to ask whether it is allowed.

WebSockets start as an HTTP request with `Upgrade: websocket`, then stay open for messages in both directions.

## Commands

```bash
curl -i https://example.com                     # headers and body
curl -sI https://example.com                    # headers only
curl -v https://example.com                     # TLS and connection details
curl -L http://example.com                      # follow redirects
curl -X POST -H 'Content-Type: application/json' -d '{"name":"asha"}' URL
curl -H 'Host: app.example.com' http://10.0.0.5 # test a virtual host before DNS exists
curl --resolve app.example.com:443:10.0.0.5 https://app.example.com   # same for HTTPS
curl -s -o /dev/null -w '%{http_code} dns:%{time_namelookup} connect:%{time_connect} total:%{time_total}\n' URL

# certificate dates and names
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

## Gotchas

- `no-cache` does not mean "do not cache". It means "check with me before using your copy". `no-store` is the one that forbids storing.
- `curl` ignores CORS. If it works in `curl` but fails in the browser, CORS is a likely reason.
- `curl -k` skips the certificate check. Use it to test, never in a script that matters.
- A site can work in a browser and fail in `curl` or an app because the server does not send its intermediate certificate. Browsers often fetch or remember it themselves.
- Browsers can keep a 301 for a long time. Use 302 until you are sure.
- 401 is about who you are, 403 is about what you may do.

## Lab

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y curl openssl python3
curl -sI http://github.com | head -3            # a redirect to HTTPS
curl -s -o /dev/null -w '%{http_code} dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} total:%{time_total}\n' https://example.com
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -issuer -dates

# your own HTTPS server with a certificate nobody trusts
cd /tmp && echo '<h1>hi</h1>' > index.html
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 1 -subj '/CN=localhost' -addext 'subjectAltName=DNS:localhost' 2>/dev/null
openssl s_server -accept 8443 -cert cert.pem -key key.pem -WWW -quiet &
SERVER=$!
sleep 1
curl https://localhost:8443/index.html          # fails: not signed by a trusted CA
curl --cacert cert.pem https://localhost:8443/index.html      # works: you chose to trust it
curl --cacert cert.pem https://127.0.0.1:8443/index.html      # fails: the name does not match
kill $SERVER
```

## Quiz

<details><summary>1. What is the difference between 502, 503 and 504?</summary>

All come from the proxy or load balancer. 502: the app gave an invalid answer or refused the connection. 503: nothing is available to handle the request. 504: the app did not answer in time.
</details>

<details><summary>2. Why should a payment request not be a plain POST that clients retry?</summary>

POST is not idempotent, so a retry can charge twice. The usual fix is an idempotency key that the server remembers.
</details>

<details><summary>3. What does TLS protect, and what can someone watching still see?</summary>

It protects the content, the path and the headers. An observer can still see the IP addresses, the amount and timing of traffic, and usually the site name from SNI.
</details>

<details><summary>4. A certificate error appears after a renewal. What do you check?</summary>

Whether the server was reloaded so it uses the new file, then the dates, the names covered, and that the full chain is served. `openssl s_client` shows all of them.
</details>

<details><summary>5. How does an ETag save bandwidth?</summary>

The client sends the ETag it has in `If-None-Match`. If nothing changed, the server answers 304 with no body.
</details>

<details><summary>6. HTTP is stateless. How does a site keep you logged in?</summary>

The browser sends a cookie or token with every request, and the server checks it each time.
</details>

---

[Previous: DNS](03-dns.md) · [Home](README.md) · [Next: Proxies](05-proxies.md)

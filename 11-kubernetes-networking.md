# Kubernetes networking

## Recall

Kubernetes expects three things from the network:

- Every pod has its own IP.
- Pods can reach each other on any node without NAT.
- Containers in the same pod share one IP and talk over `localhost`.

A CNI plugin provides this. Pods come and go and their IPs change, so you put a Service in front of them: a stable name and IP that spreads traffic over the pods matching its selector.

| Service type | Reachable from | Notes |
|---|---|---|
| ClusterIP | Inside the cluster | The default |
| NodePort | Any node's IP, port 30000 to 32767 | Built on ClusterIP |
| LoadBalancer | Outside, through a cloud load balancer | Built on NodePort by default, one per Service |
| ExternalName | Inside | Only a DNS alias to an outside name |
| Headless (`clusterIP: None`) | Inside | DNS returns the pod IPs. Used by databases in StatefulSets |

```mermaid
flowchart LR
    U[User] --> LB[Load balancer] --> IC[Ingress controller]
    IC -- "/" --> S1[Service web]
    IC -- "/api" --> S2[Service api]
    S1 --> P1[Pod]
    S1 --> P2[Pod]
    S2 --> P3[Pod]
```

An Ingress routes HTTP by host and path, so many apps share one load balancer. The Ingress object is only a set of rules. An ingress controller, such as Traefik or HAProxy, has to be installed to act on them. Gateway API is the newer replacement for Ingress.

CoreDNS gives every Service a name:

| From | Name to use |
|---|---|
| The same namespace | `web` |
| Another namespace | `web.shop` |
| Full name | `web.shop.svc.cluster.local` |

A Service IP does not belong to any machine. kube-proxy writes rules on every node that send traffic for that IP to one of the pods. Some CNI plugins, such as Cilium, can do this job themselves.

| CNI plugin | Remember it as |
|---|---|
| Flannel | Simple. No network policies on its own |
| Calico | Network policies, can route without an overlay |
| Cilium | Uses eBPF. Its policies can also filter HTTP requests |
| AWS VPC CNI | Pods get real VPC addresses |

Between nodes, a plugin either wraps packets (overlay, for example VXLAN) or tells the routers where pod ranges live (for example with BGP).

By default every pod can reach every other pod. A NetworkPolicy limits that. Once a policy selects a pod for ingress, only what policies allow gets in.

## Commands

```bash
kubectl get svc,endpointslices,ingress
kubectl get pods -o wide                    # pod IPs and nodes
kubectl describe svc web
kubectl port-forward svc/web 8080:80        # reach it from your machine
kubectl run tmp --rm -it --image=busybox --restart=Never -- sh    # a shell inside the cluster
kubectl debug -it web-abc --image=nicolaka/netshoot               # add tools to a running pod
kubectl logs -n kube-system -l k8s-app=kube-dns
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web            # must match the pod labels
  ports:
    - port: 80          # the Service's port
      targetPort: 8080  # the container's port
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: traefik
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

## Gotchas

- A Service with no endpoints is the most common fault. Either the selector does not match the pod labels, or the pods are not Ready. `kubectl get endpointslices` shows it.
- A pod gets traffic only while its readiness probe passes. A failing liveness probe restarts the container instead.
- `port` is the Service's, `targetPort` is the container's, `nodePort` is the node's.
- NetworkPolicy does nothing if the CNI plugin does not support it, and gives no warning.
- If you restrict egress, allow DNS (port 53, UDP and TCP) or every name lookup fails.
- You usually cannot ping a ClusterIP. Test the port instead.
- An Ingress with no address usually means no controller is installed or the class name is wrong.
- The widely used Ingress NGINX controller has been retired. Choose another one, or Gateway API, for new clusters.

## Lab

This starts a one-node cluster (k3s) inside a container. It needs about 1 GB of memory.

```bash
docker run -d --name k3s --privileged rancher/k3s:v1.37.4-k3s1 server
docker exec -it k3s sh
```

Wait about a minute, then paste this inside it:

```bash
until kubectl get nodes 2>/dev/null | grep -q ' Ready'; do sleep 2; done
until kubectl -n default get sa default >/dev/null 2>&1; do sleep 2; done
kubectl create deployment web --image=nginx:alpine --replicas=2
kubectl expose deployment web --port=80
kubectl rollout status deployment web --timeout=180s
kubectl get pods -o wide
kubectl get svc,endpointslices

# a client pod that uses the Service by name
kubectl run client --image=busybox --restart=Never -- sleep 3600
kubectl wait --for=condition=Ready pod/client --timeout=120s
kubectl exec client -- wget -qO- -T 3 http://web | grep title
kubectl exec client -- nslookup web.default.svc.cluster.local
kubectl exec client -- cat /etc/resolv.conf

# break the selector: no endpoints, no answer
kubectl patch svc web -p '{"spec":{"selector":{"app":"wrong"}}}'
sleep 3
kubectl get endpointslices
kubectl exec client -- wget -qO- -T 3 http://web
kubectl patch svc web -p '{"spec":{"selector":{"app":"web"}}}'

# allow only pods labelled role=friend
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-friends-only
spec:
  podSelector:
    matchLabels:
      app: web
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: friend
EOF
sleep 10
kubectl exec client -- wget -qO- -T 3 http://web || echo "blocked by the policy"
kubectl label pod client role=friend
sleep 10
kubectl exec client -- wget -qO- -T 3 http://web | grep title
```

Type `exit`, then clean up:

```bash
docker rm -f -v k3s
```

## Quiz

<details><summary>1. Why not use pod IPs directly?</summary>

A pod gets a new IP whenever it is replaced. A Service keeps the same name and IP and sends traffic only to pods that are ready.
</details>

<details><summary>2. A Service does not respond. What do you check, in order?</summary>

Endpoints (`kubectl get endpointslices`), then the selector and labels, pod readiness, `targetPort`, whether the app listens on 0.0.0.0, and network policies. Test from a temporary pod inside the cluster.
</details>

<details><summary>3. What is the difference between a LoadBalancer Service and an Ingress?</summary>

A LoadBalancer Service gives one Service its own external address, usually at layer 4. An Ingress works at layer 7 and serves many Services by host and path behind one address.
</details>

<details><summary>4. How does a pod in namespace shop reach a Service called db in namespace data?</summary>

`db.data`, or in full `db.data.svc.cluster.local`.
</details>

<details><summary>5. How do you allow only the api pods to reach the database?</summary>

A NetworkPolicy that selects the database pods and allows ingress from pods labelled as api, on port 5432. The CNI plugin has to support policies.
</details>

<details><summary>6. What does a CNI plugin do when a pod starts?</summary>

It creates the pod's network interface, gives it an IP, and sets up the routes so other pods can reach it.
</details>

---

[Previous: Docker networking](10-docker-networking.md) · [Home](README.md) · [Next: Cloud networking](12-cloud-networking.md)

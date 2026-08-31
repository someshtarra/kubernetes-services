# Headless Service Hands-On Lab

## Overview
A **Headless Service** (`clusterIP: None`) bypasses Kubernetes proxy routing. Instead of returning a single virtual IP, CoreDNS directly returns the A/AAAA records for all ready Pods matching the selector. When paired with a `StatefulSet`, it also creates unique deterministic DNS A records for each individual Pod (e.g., `web-stateful-0.web-headless.default.svc.cluster.local`).

---

## Architecture Flow

```text
                  Client (Inside Cluster)
                            │
                            │ DNS Query: web-headless.default.svc.cluster.local
                            ▼
               ┌────────────────────────┐
               │    CoreDNS Server      │
               │ (Returns all Pod IPs)  │
               └────────────┬───────────┘
                            │ A records: [10.244.1.20, 10.244.2.25, 10.244.1.21]
            ┌───────────────┼───────────────┐
            │               │               │
            ▼               ▼               ▼
     ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
     │web-stateful-0│ │web-stateful-1│ │web-stateful-2│
     │ 10.244.1.20 │ │ 10.244.2.25 │ │ 10.244.1.21 │
     │  Port 8080  │ │  Port 8080  │ │  Port 8080  │
     └─────────────┘ └─────────────┘ └─────────────┘
```

---

## 1. Deploy the Headless Service and StatefulSet

```bash
kubectl apply -f service.yaml
kubectl apply -f statefulset.yaml
```

Verify the Headless Service has `CLUSTER-IP: None`:
```bash
kubectl get svc web-headless
```

Verify the StatefulSet Pods start sequentially (`web-stateful-0`, `web-stateful-1`, `web-stateful-2`):
```bash
kubectl get pods -l app=web-headless-app -o wide
```

---

## 2. Deploy the DNS Debugger Pod

```bash
kubectl apply -f dns-test.yaml
kubectl wait --for=condition=Ready pod/dns-debugger --timeout=60s
```

---

## 3. Query CoreDNS for the Headless Service

```bash
kubectl exec -it dns-debugger -- nslookup web-headless
```

**Output:**
```text
Server:		10.96.0.10
Address:	10.96.0.10#53

Name:	web-headless.default.svc.cluster.local
Address: 10.244.1.20
Address: 10.244.2.25
Address: 10.244.1.21
```

Notice that CoreDNS returns the IP addresses of all 3 Pods rather than a single virtual IP!

---

## 4. Query CoreDNS for Individual StatefulSet Pods

```bash
kubectl exec -it dns-debugger -- nslookup web-stateful-0.web-headless
kubectl exec -it dns-debugger -- nslookup web-stateful-1.web-headless
kubectl exec -it dns-debugger -- nslookup web-stateful-2.web-headless
```

**Output for `web-stateful-0.web-headless`:**
```text
Name:	web-stateful-0.web-headless.default.svc.cluster.local
Address: 10.244.1.20
```

---

## 5. Direct Pod-to-Pod Communication Test

```bash
kubectl exec -it dns-debugger -- curl -s http://web-stateful-0.web-headless:8080
kubectl exec -it dns-debugger -- curl -s http://web-stateful-1.web-headless:8080
```

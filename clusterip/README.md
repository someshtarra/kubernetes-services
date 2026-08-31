# ClusterIP Service Hands-On Lab

## Overview
A `ClusterIP` Service provides a single stable virtual IP address to access a dynamic pool of Pods across your Kubernetes cluster. Traffic arriving at the `ClusterIP:port` is automatically load-balanced across the matching backend Pods on `targetPort`.

---

## Architecture Flow

```text
                  Client (Inside Cluster)
                            │
                            │ (http://web-service:80 or 10.96.0.100:80)
                            ▼
               ┌────────────────────────┐
               │    ClusterIP Service   │
               │   (Virtual IP: 10.96.x)│
               │        Port: 80        │
               └────────────┬───────────┘
                            │
              kube-proxy / iptables / IPVS
             (L4 Transport Load Balancing)
            ┌───────────────┼───────────────┐
            │               │               │
            ▼               ▼               ▼
     ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
     │    Pod 1    │ │    Pod 2    │ │    Pod 3    │
     │ 10.244.1.10 │ │ 10.244.2.14 │ │ 10.244.1.11 │
     │  Port 8080  │ │  Port 8080  │ │  Port 8080  │
     └─────────────┘ └─────────────┘ └─────────────┘
```

---

## 1. Deploy the Backend Pods

```bash
kubectl apply -f deployment.yaml
```

Verify the pods are running and ready:
```bash
kubectl get pods -l app=web -o wide
```

---

## 2. Deploy the ClusterIP Service

```bash
kubectl apply -f service.yaml
```

Verify the Service and allocated Virtual IP:
```bash
kubectl get svc web-service
```

---

## 3. Inspect EndpointSlices

```bash
kubectl get endpoints web-service
kubectl get endpointslices -l kubernetes.io/service-name=web-service -o wide
```

---

## 4. Test Traffic Load Balancing

Run a temporary test pod:
```bash
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never -- sh
```

Inside the shell, make multiple requests:
```sh
for i in $(seq 1 6); do curl -s http://web-service; done
```

You will observe responses rotating across different pod hostnames:
```text
Response from Pod: web-app-765bf9cd7f-8x2jk | Server IP: 10.244.1.10
Response from Pod: web-app-765bf9cd7f-m4q9p | Server IP: 10.244.2.14
Response from Pod: web-app-765bf9cd7f-pl98z | Server IP: 10.244.1.11
```

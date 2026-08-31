# Kubernetes Service Troubleshooting Runbook

This runbook guides DevOps engineers step-by-step through debugging Kubernetes Service and DNS resolution failures.

---

## Triage Matrix

| Symptom | Probable Cause | Diagnostic Command | Remediation |
| :--- | :--- | :--- | :--- |
| `curl: (7) Failed to connect to <svc>` | No backend endpoints | `kubectl describe svc <svc>` | Fix label selector in Service YAML |
| `nslookup: can't resolve '<svc>'` | CoreDNS down or wrong namespace | `kubectl get pods -n kube-system -l k8s-app=kube-dns` | Restart CoreDNS / Verify FQDN |
| Headless returns fewer IPs than pods | Pods failing readiness checks | `kubectl get pods -o wide` | Fix application health check / readinessProbe |
| Request hangs / timeouts | Port vs targetPort mismatch or firewall | `kubectl get svc <svc> -o yaml` | Verify containerPort matches targetPort |
| Connection refused on Pod IP | App not listening on `0.0.0.0` | `kubectl logs <pod>` | Bind container app to `0.0.0.0` (not `127.0.0.1`) |

---

## Problem 1: Service Has No Endpoints (Selector Mismatch)

### Step 1: Check Endpoints and EndpointSlices
```bash
kubectl get endpoints <service-name>
kubectl get endpointslices -l kubernetes.io/service-name=<service-name>
```

If `<none>` is returned, Kubernetes cannot find any Pods matching the selector.

### Step 2: Compare Service Selector with Pod Labels
```bash
# View Service selector:
kubectl get svc <service-name> -o jsonpath='{.spec.selector}'

# View running Pod labels:
kubectl get pods --show-labels
```

### Step 3: Inspect Service Events
```bash
kubectl describe svc <service-name>
```

Look at the `Endpoints:` line. If empty, update your `spec.selector` in the Service manifest to match the Pods' `metadata.labels`.

---

## Problem 2: Headless Service Missing Pod IPs (Readiness Probe Failure)

Headless Services only return DNS records for Pods in the **Ready** condition (unless `publishNotReadyAddresses: true` is configured).

### Step 1: Check Pod Readiness
```bash
kubectl get pods -l app=<label>
```
Look for `0/1 READY` or `CrashLoopBackOff`.

### Step 2: Inspect Probe Configuration
```bash
kubectl describe pod <pod-name>
```
Look at `Events:` for `Readiness probe failed: ...`.

### Step 3: Verify Container Port & Listening Address
If the app inside the container binds to `localhost` (`127.0.0.1`) instead of `0.0.0.0`, external requests or probe requests from the kubelet will fail.

---

## Problem 3: Cluster DNS Resolution Failure (CoreDNS Issues)

### Step 1: Verify CoreDNS Pods & Service
```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get svc -n kube-system kube-dns
```

### Step 2: Check CoreDNS Logs
```bash
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=100
```

### Step 3: Test from Inside the Cluster using `dnsutils`
```bash
kubectl run dns-debug --image=registry.k8s.io/e2e-test-images/jessie-dnsutils:1.7 --rm -it --restart=Never -- nslookup kubernetes.default
```

### Step 4: Verify Cross-Namespace FQDN
If the client pod is in namespace `dev` and the service is in namespace `prod`, querying `my-service` will fail. Use the Fully Qualified Domain Name (FQDN):
```text
<service-name>.<namespace>.svc.cluster.local
```

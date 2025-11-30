# gateway-api

YAML manifests for deploying an NGINX Gateway API example with cert-manager and Let's Encrypt.

Files included
- `deployment.yaml` — Deployment + Service for a sample NGINX app
- `gateway.yaml` — Gateway resource (HTTP + HTTPS listeners)
- `httproute.yaml` — HTTPRoute for the app hostname
- `clusterissuer.yaml` — cert-manager ClusterIssuer (Let's Encrypt)
- `certificate.yaml` — cert-manager Certificate referencing the ClusterIssuer
- `acme-challenge-httproute.yaml` — HTTPRoute for ACME HTTP-01 solver 



Usage
1. Adjust DNS names and namespaces in the manifests (search for `nginx.com` and `nginx-gateway`).
2. Apply manifests in order:

```bash
kubectl apply -f clusterissuer.yaml
kubectl apply -f certificate.yaml
kubectl apply -f deployment.yaml
kubectl apply -f gateway.yaml
kubectl apply -f httproute.yaml
kubectl apply -f acme-challenge-httproute.yaml
kubectl get services -A | grep solver.  # Get the solver using this command and update it on cluster issuer
```

Notes
- Update the ClusterIssuer email to a valid address before using in production.
- `deployment.yaml` currently does not include resource requests/limits; add `resources.requests` and `resources.limits` for production.
- Cert-manager and Gateway API CRDs must be installed in the cluster beforehand.



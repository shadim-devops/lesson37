# PSA report

## Test
Manifest `deployments/prod-nginx-bad.yaml` was created for namespace `app-prod`, where Pod Security Admission is set to `restricted`.

## Expected error
The Deployment object can be accepted by Kubernetes, but the ReplicaSet cannot create Pods because the Pod template violates the `restricted` policy.

Typical reasons:

- `runAsNonRoot` is missing
- `allowPrivilegeEscalation: false` is missing
- `seccompProfile` is missing
- Linux capabilities are not dropped

## Fix
Use `deployments/prod-nginx-fixed.yaml`. It contains:

- `runAsNonRoot: true`
- `runAsUser: 101`
- `fsGroup: 101`
- `seccompProfile: RuntimeDefault`
- `allowPrivilegeEscalation: false`
- `capabilities.drop: [ALL]`

## Useful commands

```bash
kubectl apply -f deployments/prod-nginx-bad.yaml
kubectl get events -n app-prod
kubectl describe rs -n app-prod

kubectl apply -f configmaps/custom-nginx-conf-prod.yaml
kubectl apply -f deployments/prod-nginx-fixed.yaml
kubectl get pods -n app-prod
```

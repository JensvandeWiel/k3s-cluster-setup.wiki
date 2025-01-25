## Dashboard
1. Add kubernetes-dashboard repository

```shell
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
```

2. Deploy a Helm Release named "kubernetes-dashboard" using the kubernetes-dashboard chart

```shell
helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --create-namespace --namespace kubernetes-dashboard
```

3. Create service account

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
```

```shell
kubectl apply -f service-account.yaml
```

4.  Create ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
```

```shell
kubectl apply -f crb.yaml
```

5. Get bearer token for service account to use on the dashboard

```shell
kubectl -n kubernetes-dashboard create token admin-user
```

6. Forward the port

```shell
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443
```

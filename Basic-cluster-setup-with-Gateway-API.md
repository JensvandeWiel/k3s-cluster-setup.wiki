# No TLS
## Install k3s
```shell
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC='--disable=traefik' sh -
```
## Install crds
```
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.0/experimental-install.yaml
```
## Install Traefik
```yaml
# values.yaml
providers:
  kubernetesIngress:
    enabled: false
  kubernetesGateway:
    enabled: true
gateway:
  namespacePolicy: All
  listeners:
    web:
      port: 80
ports:
  web:
    port: 80
```
#### Install traefik
```shell
helm repo add traefik https://traefik.github.io/charts
helm repo update
kubectl create namespace traefik
helm install --namespace traefik traefik traefik/traefik -f values.yaml
```
#### Delete standard gateway
```shell
kubectl delete gateway traefik-gateway -n traefik
```

## Example deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-world
  labels:
    app: hello-world
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-world
  template:
    metadata:
      labels:
        app: hello-world
    spec:
      containers:
        - name: hello-world
          image: nginx:latest
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: hello-world
spec:
  selector:
    app: hello-world
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: hello-world-gateway
spec:
  gatewayClassName: traefik
  listeners:
    - name: http
      protocol: HTTP
      port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: hello-world-route
spec:
  parentRefs:
    - name: hello-world-gateway
  hostnames:
    - "alpacaislands.nl"
  rules:
    - backendRefs:
        - name: hello-world
          port: 80
```
# With TLS
## Install k3s
```shell
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC='--disable=traefik' sh -
```

## Install crds
```
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.0/experimental-install.yaml
```
## Install Traefik
```yaml
providers:
  kubernetesIngress:
    enabled: true
  kubernetesGateway:
    enabled: true
gateway:
  namespacePolicy: All
  listeners:
    web:
      port: 80
ports:
  web:
    port: 80
  websecure:
    port: 443
```
#### Install Traefik
```shell
helm repo add traefik https://traefik.github.io/charts
helm repo update
kubectl create namespace traefik
helm install --namespace traefik traefik traefik/traefik -f values.yaml
```
#### Delete standard gateway
```shell
kubectl delete gateway traefik-gateway -n traefik
```
## Install cert-manager:
```
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true \
  --set "extraArgs={--enable-gateway-api}"
```
#### Create ClusterIssuer:
```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-production
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
	# Replace with your value
    email: <YOUR_EMAIL>
    privateKeySecretRef:
      name: letsencrypt-production
    solvers:
    - http01:
        ingress:
          class: traefik
```
## Example deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-world-tls
  labels:
    app: hello-world-tls
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-world-tls
  template:
    metadata:
      labels:
        app: hello-world-tls
    spec:
      containers:
        - name: hello-world-tls
          image: nginx:latest
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: hello-world-tls
spec:
  selector:
    app: hello-world-tls
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: hello-world-tls-gateway
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-production
spec:
  gatewayClassName: traefik
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "alpacaislands.nl"
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: hello-world-tls-cert
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: hello-world-tls-route
spec:
  parentRefs:
    - name: hello-world-tls-gateway
  hostnames:
    - "alpacaislands.nl"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: hello-world-tls
          port: 80
```
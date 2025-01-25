This guide handles installing k3s, helm, cert-manager, external-dns, traefik ingress and traefik mesh. And you will create a example nginx deployment.

---
## 1. Install k3s (Without Default Traefik Proxy)

To install **k3s** and disable the default Traefik proxy in one step:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable=traefik" sh -
```

- The `--disable=traefik` flag ensures that **Traefik** is **not** installed by default, allowing you to install your own custom version of **Traefik**.

After installation, export the `KUBECONFIG` environment variable to manage the cluster:

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
```

---

## 2. Install Helm

**Helm** simplifies deploying applications on Kubernetes via charts.

1. Add the Helm repository and install Helm:

```bash
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

---
## 3. Install ExternalDNS with Cloudflare

**ExternalDNS** automates the management of DNS records based on your Kubernetes resources.

1. Add the Bitnami Helm repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

2. Install externaldns:

```bash
helm install external-dns bitnami/external-dns \
--create-namespace \
--namespace external-dns \
--set provider=cloudflare \
--set cloudflare.apiToken=<YOUR_CLOUDFLARE_API_TOKEN> \
--set policy=sync \
--set txtOwnerId=external-dns-k3s \
--set cloudflare.proxied=false \
--set dnsRecordsPerPage=500
```
---

## 4. Install Cert-Manager

**Cert-Manager** automates the creation and renewal of TLS/SSL certificates for secure communication.

1. Add the Jetstack Helm repository and install Cert-Manager:

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

2. Create **ClusterIssuers** for Let’s Encrypt:

- **Staging Issuer**:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    email: <YOUR_EMAIL>
    privateKeySecretRef:
      name: letsencrypt-staging
    solvers:
    - http01:
        ingress:
          class: traefik
```

- **Production Issuer**:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-production
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: <YOUR_EMAIL>
    privateKeySecretRef:
      name: letsencrypt-production
    solvers:
    - http01:
        ingress:
          class: traefik
```

3. Apply the ClusterIssuer configurations:

```bash
kubectl apply -f cluster-issuer-staging.yaml
kubectl apply -f cluster-issuer-production.yaml
```

---

## 5. Install Custom Traefik Proxy

Since **k3s** was installed without the default Traefik, you can now install **Traefik** using `traefik.github.io/charts`.

1. Add the **Traefik** Helm repository and install Traefik:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --set ports.web.port=80 \
  --set ports.websecure.port=443 \
  --set ingressClass.enabled=true \
  --set ingressClass.isDefaultClass=true
```

2. Verify the Traefik installation:

```bash
kubectl get pods -n traefik
```

---

## 6. Install Traefik Service Mesh

1. Add the Traefik Helm repository:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
```

2. Install **Traefik Mesh**:

```bash
helm install traefik-mesh traefik/traefik-mesh \
  --namespace traefik-mesh \
  --create-namespace
```

3. Verify Traefik Mesh installation:

```bash
kubectl get pods -n traefik-mesh
```

Traefik mesh is opt in, and is non invasive. The Test application does not actually use it. If you know how to let traefik use it feel free to reequest a change enabling it.

---

## 8. Deploy a Test Application with Ingress and TLS

Deploy a simple "Hello World" application and configure it with TLS using **Cert-Manager** and **Traefik**.

Create the **hello-world.yaml** file:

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
        image: nginx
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
  - port: 80
    targetPort: 80
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hello-world-ingress
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-production"
    traefik.ingress.kubernetes.io/router.entrypoints: web,websecure
spec:
  rules:
  - host: <YOUR_DOMAIN>
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: hello-world
            port:
              number: 80
  tls:
  - hosts:
    - <YOUR_DOMAIN>
    secretName: hello-world-tls
```

Replace `<YOUR_DOMAIN>` with your actual domain.

Apply the deployment:

```bash
kubectl apply -f hello-world.yaml
```

Verify the Ingress setup:

```bash
kubectl get ingress
```
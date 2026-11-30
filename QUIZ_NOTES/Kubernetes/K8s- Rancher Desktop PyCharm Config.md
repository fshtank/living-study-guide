# K8s: Rancher Desktop PyCharm Config

### Deploying with `values-rke2-dev.yaml` on Rancher Desktop

Using `values-rke2-dev.yaml` is a good choice as it is already configured for an NGINX-based Ingress controller, which is compatible with local setups. However, there are a few adjustments needed for Rancher Desktop.

#### 1. Prepare Rancher Desktop

- **Kubernetes Context:** Ensure your CLI is pointing to Rancher Desktop.

```
kubectl config use-context rancher-desktop
```
- **Ingress Controller:** Rancher Desktop uses **Traefik** by default. `values-rke2-dev.yaml` expects `nginx`.
    - *Option A (Recommended):* Install the NGINX Ingress Controller in Rancher Desktop.
    - *Option B:* Override the ingress class to `traefik` in the Helm command (shown below).

#### 2. Configure Local Hostnames

The `values-rke2-dev.yaml` file uses subdomains like `dev.ClrSk.dejavuai.com`. To access these locally, add them to your `/etc/hosts` file:

```
# Add to /etc/hosts
127.0.0.1 dev.ClrSk.dejavuai.com dev-core-api.ClrSk.dejavuai.com dev-auth.ClrSk.dejavuai.com dev-rest-api.ClrSk.dejavuai.com
```

#### 3. Run the Helm Deployment

Run this command from the `/Users/rickfisher/Development/ClrSk-API/ClrSk_helm_docker_compose/helm` directory.

We will override the `ingressClassName` to `traefik` (Rancher's default) and ensure the `cloudProvider` is set correctly for a local run.

```
helm upgrade --install ClrSk ./ \
  -f values-rke2-dev.yaml \
  --set global.ingress.className=traefik \
  --set ingressWeb.className=traefik \
  --set ingressCore.className=traefik \
  --set ingressAuth.className=traefik \
  --set ingressRestApi.className=traefik \
  --namespace dev1-ClrSk-dejavuai-com --create-namespace
```

#### 4. Handling Private Images (ECR)

Both `aws-dev` and `rke2-dev` files point to an AWS ECR repository (`816069138028.dkr.ecr.us-east-1.amazonaws.com`).

- Ensure you have a Kubernetes secret named `ecr-secret` in the `dev1-ClrSk-dejavuai-com` namespace.
- Alternatively, log in to ECR on your host machine so Rancher Desktop can pull the images if it's sharing the host's Docker daemon.

#### 5. Verify the Status

```
# Check Pods
kubectl get pods -n dev1-ClrSk-dejavuai-com

# Check Ingress
kubectl get ingress -n dev1-ClrSk-dejavuai-com
```

Once running, you should be able to access the Web UI at `https://dev.ClrSk.dejavuai.com` (note: you may need to accept the self-signed certificate warning in your browser).

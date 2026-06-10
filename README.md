# Kubernetes Samples

Small workspace demonstrating a sample Node app and an nginx deployment for Kubernetes.

**Repository structure**
- sample1/: sample Node app and Kubernetes deployment
- deployment/: additional manifests (nginx-deployment.yaml)

**Prerequisites**
- Docker (or a local registry / kind/minikube)
- kubectl configured to your cluster

**Deploy `sample1`**
1. Build the Docker image from `sample1`:

```bash
docker build -t sample1:latest ./sample1
```

2. (Optional) Tag and push to your registry if cluster can't access local images:

```bash
docker tag sample1:latest <registry>/sample1:latest
docker push <registry>/sample1:latest
```

3. Apply the sample deployment manifest:

```bash
kubectl apply -f sample1/deployment.yaml
```

**Deploy nginx manifest**

```bash
kubectl apply -f deployment/nginx-deployment.yaml
```

**Troubleshooting / common commands**
- Check pods: `kubectl get pods`
- View deployment: `kubectl get deploy`
- View logs: `kubectl logs deployment/<name>`
- Describe failing pod: `kubectl describe pod <pod-name>`

If you'd like, I can run these commands, push images to a registry, or adapt the manifests for `kind`/`minikube`.

# Hello World Application

Simple Kubernetes application managed by ArgoCD.

## Application Details

- **Image**: `gcr.io/google-samples/hello-app`
- **Replicas**: 2
- **Port**: 8080
- **Access**: http://hello-world.local

## Manifests

- `deployment.yaml` - Kubernetes Deployment
- `service.yaml` - ClusterIP Service
- `ingress.yaml` - NGINX Ingress

## Deploying

This application is automatically deployed by ArgoCD from the `practice-argo` configuration repository.

Any changes pushed to this repository will be automatically synced to the Kubernetes cluster.

## Version Management

Update the image version in `deployment.yaml` to deploy a new version:

```yaml
image: gcr.io/google-samples/hello-app:2.0
```

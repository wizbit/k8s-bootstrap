# k8s-bootstrap

This uses Argocd to bootstrap my local clusters. 

## To boot all bootstrap apps

Install one or more k8s clusters with argocd in the primary cluster. See https://github.com/wizbit/k3d-istio-multicluster as an example 

```shell
kubectl apply -f bootstrap/system.yaml
```

And watch Traefik, Cert-Manager & Keda install across all clusters.

## To install an individual app

```shell
kubectl apply -f apps/<app-name>/appset.yaml
```
# Lab 17 — Déploiement d'une Architecture Microservices sur Kubernetes

Manifestes Kubernetes complets dans `k8s-manifests/` : namespace `microservices-lab`, `Deployment` + `Service` (`ClusterIP`) pour `user-service` (`8081`), `product-service` (`8082`) et `order-service` (`8083`), sondes `livenessProbe` / `readinessProbe`, `resources` (`requests`/`limits`) et gateway `NodePort` (`user-service-gateway`, port `30081`).

## Exécution

```bash
kubectl apply -f k8s-manifests/namespace.yaml
kubectl apply -f k8s-manifests/
kubectl get pods -n microservices-lab
kubectl get services -n microservices-lab
kubectl scale deployment product-service -n microservices-lab --replicas=4
kubectl rollout status deployment user-service -n microservices-lab
kubectl rollout undo deployment user-service -n microservices-lab
```

## Captures

**Figure 01 — Manifestes YAML créés et validés.**

![Manifestes microservices K8s](captures/01-manifestes-microservices-k8s.png)

> **Remarque :** Aucun cluster Kubernetes actif n'était configuré sur ce poste lors de la génération. Les étapes runtime (`kubectl apply`, DNS interne, scaling, self-healing, rolling update, rollback) nécessitent un cluster actif.

**Figure 02 — Audit structurel complet des manifestes Kubernetes (PyYAML).**

![Audit manifestes K8s](captures/02-audit-manifestes.png)

## Captures GitHub réelles

**Page principale du dépôt GitHub.**

![Dépôt GitHub](captures/03-github-repo.png)

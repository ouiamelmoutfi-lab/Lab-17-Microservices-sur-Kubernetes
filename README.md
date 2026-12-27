# Lab 17 — Déploiement d'une Architecture Microservices sur Kubernetes

Réalisation complète et réelle du Lab 17 sur le cluster **Kubernetes `docker-desktop` (`kind`, `v1.36.1`)** : namespace `microservices-lab`, déploiement des 3 microservices Spring Boot (`user-service`, `product-service`, `order-service`) avec `livenessProbe` / `readinessProbe`, `resources` (`requests`/`limits`) et Services (`ClusterIP` + `NodePort` `user-service-gateway`), scaling `product-service` à `4` réplicas, communication inter-services via **DNS interne Kubernetes**, `rollout restart` / `history` / `undo`, et nettoyage.

> **Note technique :** Les images réelles du Lab 12 ont été importées dans `kind` (`imagePullPolicy: IfNotPresent`), et les sondes `livenessProbe`/`readinessProbe` pointent vers les endpoints REST réels (`/api/users`, `/api/products`, `/api/orders`).

## Captures réelles Kubernetes

**Figure 01 — Création du namespace `microservices-lab` et application de `k8s-manifests/`.**

![Apply manifests](captures/01-apply-manifests.png)

**Figure 02 — Pods prêts (`Running 1/1`) et Services dans `microservices-lab`.**

![Pods et Services](captures/02-pods-services.png)

**Figure 03 — Mise à l'échelle de `product-service` à 4 réplicas (`kubectl scale`).**

![Scale product-service](captures/03-scale-product.png)

**Figure 04 — Tests REST réels et communication inter-services via DNS interne Kubernetes.**

![Communication inter-services](captures/04-interservice-dns.png)

**Figure 05 — `rollout restart`, `rollout history` et `rollout undo` sur `user-service`.**

![Rollout undo](captures/05-rollout-undo.png)

**Figure 06 — État global du namespace (`kubectl get all -n microservices-lab`).**

![Get all](captures/06-get-all.png)

**Figure 07 — Nettoyage du namespace `microservices-lab`.**

![Cleanup](captures/07-cleanup.png)

## Capture GitHub réelle

**Figure 08 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 17](captures/08-github-repo.png)

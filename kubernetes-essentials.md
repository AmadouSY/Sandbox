***

### Contexte de la formation

Formation Kubernetes
Dates : 03/11/2025 → 04/11/2025[^1][^2]

***

### Architecture Kubernetes

- Un **cluster Kubernetes** est composé de nœuds maîtres (control plane) et de nœuds workers qui exécutent les Pods.[^2][^3]
- Le **Pod** est la plus petite unité déployable de Kubernetes, qui encapsule un ou plusieurs conteneurs partageant réseau et stockage.[^4][^2]


#### Control Plane (anciennement “master”)

- **API Server** : point d’entrée de toutes les requêtes (kubectl, API), expose l’API Kubernetes.[^3][^2]
- **etcd** : base de données clé/valeur qui stocke l’état de configuration du cluster (cerveau de Kubernetes).[^2][^3]
- (Complément) Autres composants importants du control plane :
    - **kube-scheduler** : choisit sur quel nœud exécuter chaque Pod selon ressources, affinités, etc.[^3][^2]
    - **controller-manager** : gère les boucles de contrôle (ReplicaSet, Node, Job, etc.).[^2][^3]


#### Nœud Worker

- **kubelet** : agent sur chaque nœud worker, s’assure que les pods décrits dans l’API sont bien créés et tournent.[^3][^2]
- **kube-proxy** (ou équivalent CNI) : gère le routage réseau et la mise en œuvre des Services sur les nœuds.[^5][^2]

***

### Outils d’installation / de test

#### Outil d’orchestration / bootstrap

- **kubeadm** : outil officiel pour initialiser et configurer un cluster Kubernetes “on-premise”.[^2][^3]


#### Tests en local

- **minikube** : cluster local sur une VM, très utilisé pour le développement.[^6][^1]
- **kind** : Kubernetes in Docker, pratique pour les tests CI.[^1][^6]
- **Docker Desktop (Kubernetes single node)** : cluster simple pour dev sur poste.[^6][^1]
- **K3s** : distribution Kubernetes légère (souvent sur Raspberry Pi ou petits environnements).[^1][^6]
- **Multipass** : permet de lancer des VMs rapidement pour héberger un cluster (souvent combiné avec kubeadm/minikube).[^6][^1]


#### Clusters on‑premise

- **kubeadm**
- **Rancher** : plateforme de gestion multi-cluster Kubernetes.[^3][^6]
- **Docker EE / Mirantis Kubernetes** : solutions commerciales Kubernetes.[^6][^3]


#### Cloud providers (exemples de managed Kubernetes)

- **AKS** : Azure Kubernetes Service.[^1][^3]
- **Scaleway Kapsule** (Scaleway) : service Kubernetes managé.[^1][^6]

***

### kubectl et configuration

- **kubectl** : CLI client pour interagir avec l’API Kubernetes (création, lecture, mise à jour, suppression de ressources).[^7][^8]
- **KUBECONFIG** : fichier de configuration contenant les clusters, utilisateurs et contextes (authentification, droits, namespace par défaut, etc.).[^8][^7]

Commandes fréquentes :

- `kubectl get pods` : liste les Pods du namespace courant.[^7][^8]
- `kubectl describe pod <nom>` : affiche les détails d’un Pod.[^8][^7]
- `kubectl get services` : liste les Services.[^7][^8]
- `kubectl apply -f <fichier.yaml>` : crée ou met à jour une ressource à partir d’un YAML (déclaratif).[^8][^7]
- `kubectl logs <pod>` : affiche les logs d’un Pod.[^9][^7]
- `kubectl exec -it <pod> -- /bin/bash` (ou `/bin/sh`) : ouvre un shell dans un conteneur pour debug.[^9][^7]

```
- `kubectl delete <kind> <nom>` : supprime une ressource.[^7][^8]
```

- `kubectl scale deployment <nom> --replicas=N` : change le nombre de réplicas.[^9][^7]

```
- `kubectl rollout status deployment/<nom>` / `kubectl rollout undo deployment/<nom>` : suivre ou annuler un déploiement.[^9][^7]
```

(À corriger dans tes notes : c’est `kubectl`, pas `kubelect`.)[^8][^7]

***

### Ressources de base (kind)

Types fréquents : `Pod`, `Service`, `Namespace`, `PersistentVolumeClaim (pvc)`, `ReplicaSet (rs)`, `Deployment (deploy)`, `Job`, `CronJob`, `Secret`, `ConfigMap`.[^10][^4]

Raccourcis kubectl :

- Service : `svc`
- Namespace : `ns`
- ReplicaSet : `rs`
- Deployment : `deploy`[^10][^8]

***

### Pods

- **Plus petite unité** de déploiement dans Kubernetes.[^4][^2]
- Contient de **1 à N conteneurs**, partageant IP, port et volumes.[^4][^2]
- Permet de définir des **limites de ressources** (CPU, mémoire, etc.).[^4][^2]
- Bonne pratique courante : **1 Pod = 1 conteneur** applicatif principal (sidecars possibles), pour simplifier la scalabilité horizontale.[^4][^2]

***

### Services

- Un **Service** fournit un point d’accès réseau stable (DNS/IP) aux Pods, malgré la nature éphémère de ceux‑ci.[^5][^3]
- Le Service sélectionne les Pods via des **labels** (selector).[^5][^8]

Types principaux :

- **ClusterIP** (par défaut) :
    - Accès interne au cluster uniquement.[^5][^3]
    - Utilisé pour la communication entre Pods / microservices.[^5][^3]
- **NodePort** :
    - Expose le Service sur un port fixe sur chaque nœud (port dans la plage 30000–32767).[^3][^5]
    - Permet un accès externe simple via `IP_du_nœud:NodePort`.[^5][^3]
- **LoadBalancer** :
    - Demande un load balancer externe au cloud provider qui pointe vers le NodePort/ClusterIP.[^3][^5]
    - Fournit une IP publique dédiée et distribue le trafic.[^5][^3]

***

### Namespaces

- Les **namespaces** servent à organiser et isoler les ressources (projets, équipes, environnements…).[^10][^6]
- Namespace par défaut : `default`.[^10][^6]
- Un namespace contient Pods, Services, ReplicaSets, Deployments, ConfigMaps, Secrets, etc.[^10][^6]
- Les namespaces **ne sont pas imbriquables** ; hiérarchie plate.[^6][^10]
- Il faut créer un namespace avant d’y créer des ressources.[^10][^6]

Utilisation :

- `kubectl -n <namespace> get pods` : agit dans le namespace indiqué.[^7][^8]
- `kubectl config set-context --current --namespace=<ns>` : change le namespace par défaut du contexte courant.[^8][^7]

***

### Persistance et stockage

- Par défaut, quand un conteneur/Pod est détruit, les données locales sont perdues.[^2][^1]
- Pour garder les données, on utilise des **Volumes** et des **PersistentVolumeClaims (PVC)** liés à une **StorageClass**.[^1][^2]

Types d’accès fréquents pour les volumes :

- **ReadWriteOnce (RWO)** : monté en lecture/écriture par un seul nœud à la fois.[^2][^1]
- **ReadWriteMany (RWX)** : monté en lecture/écriture par plusieurs nœuds.[^1][^2]
- **ReadOnlyMany (ROX)** : monté en lecture seule par plusieurs nœuds.[^2][^1]

Bonne pratique :

- Éviter de mettre des **bases de données critiques** directement dans Kubernetes, ou alors avec une stack spécialisée (StatefulSet, stockage adapté, opérateur DB, sauvegardes robustes).[^4][^1]

***

### ReplicaSet

- Un **ReplicaSet** maintient un nombre voulu de réplicas d’un Pod (scalabilité horizontale simple).[^4][^3]
- En pratique, on ne crée presque jamais un ReplicaSet seul : il est généralement géré par un Deployment.[^11][^4]

***

### Deployment

- Un **Deployment** gère le cycle de vie d’un ReplicaSet et donc des Pods associés.[^11][^4]
- Il permet les mises à jour contrôlées, les rollbacks, et la scalabilité.[^11][^4]

Stratégies de déploiement courantes :

- **Recreate** :
    - Stoppe toutes les anciennes instances puis démarre les nouvelles (downtime).[^11][^4]
- **RollingUpdate** :
    - Remplace progressivement les Pods par des nouveaux, sans interruption de service (contrôle du maxUnavailable et maxSurge).[^11][^4]
- **Blue‑Green** (pattern d’architecture, pas une stratégie native, mais réalisable) :
    - Deux environnements (blue et green), on bascule le trafic d’un coup vers la nouvelle version.[^12][^4]

Lifecycle / hooks :

- Possibilité de définir des **hooks** (preStop, postStart) pour exécuter des tâches à des moments précis du cycle de vie du conteneur.[^3][^2]

Rollout :

- `kubectl rollout status deployment/<nom>` : suivre le déploiement.[^9][^7]
- `kubectl rollout history deployment/<nom>` : voir l’historique.[^9][^7]
- `kubectl rollout undo deployment/<nom>` : revenir à la révision précédente.[^7][^9]

***

### Secrets

- Les **Secrets** stockent des informations sensibles (mots de passe, tokens, clés, etc.) dans etcd de façon encodée (Base64), chiffrable côté cluster.[^6][^8]
- Ils sont référencés dans les Pods via variables d’environnement ou volumes.[^8][^6]

Commandes :

```
- `kubectl create secret <type> <secret_name> --from-literal=<key>=<value>` (souvent `generic`).[^7][^6]
```

- `kubectl edit secret <secret_name>` : éditer un secret (attention à la sécurité).[^6][^7]
- `kubectl get secrets` / `kubectl describe secret <nom>` : lister et inspecter.[^7][^6]

Types fréquents :

- **generic** : créé à partir de littéraux ou de fichiers.[^6][^7]
- **docker-registry** : permet l’authentification auprès d’un registry privé.[^7][^6]

***

### ConfigMap

- Un **ConfigMap** stocke de la configuration non sensible (fichiers de config, paires clé/valeur, paramètres applicatifs).[^13][^7]
- Monté dans les Pods comme variables d’environnement ou fichiers.[^13][^7]

Commandes typiques :

- `kubectl create configmap <nom> --from-literal=clé=valeur` ou `--from-file=...`.[^13][^7]
- `kubectl get configmaps` / `kubectl describe configmap <nom>`.[^13][^6]

***

### Scheduling : selector et affinity

- **nodeSelector** : contrainte simple qui force un Pod à être programmé sur un nœud ayant des labels précis.[^2][^3]
- **nodeAffinity** : mécanisme plus avancé que nodeSelector, permettant des règles `requiredDuringSchedulingIgnoredDuringExecution` ou `preferredDuringSchedulingIgnoredDuringExecution`.[^3][^2]

***

### Jobs et CronJobs

- API standard : `batch/v1` pour Job et CronJob.[^14][^1]
- Un **Job** exécute une tâche jusqu’à complétion (batch, migration, traitement ponctuel).[^1][^4]
- On peut définir une **retryPolicy** (`OnFailure`, `Never`, etc.) et un nombre de tentatives.[^4][^1]

Types :

- **Job** :
    - Exécuté une (ou plusieurs) fois jusqu’à succès, puis terminé.[^1][^4]
- **CronJob** :
    - Planifie des Jobs à la manière de `cron` (champ `spec.schedule`).[^14][^1]
    - Idéal pour backups, tâches de nettoyage, rapports périodiques.[^14][^1]

***

### Helm

- **Helm** : gestionnaire de packages pour Kubernetes (les paquets sont des *charts*).[^8][^6]
- Permet de déployer des applications complètes (multi‑ressources) avec des valeurs paramétrables.[^8][^6]
- Catalogues de charts : `artifacthub` est une place de marché/registry centralisée de charts et d’opérateurs.[^6][^8]

***

### Ingress et Gateway API

- Un **Ingress** n’est pas un Service, mais une ressource Kubernetes qui définit des règles de routage HTTP/HTTPS vers des Services internes, via un **Ingress Controller** (souvent NGINX).[^15][^5]
- Il permet un reverse proxy configurable, hébergement virtuel (host-based), chemins (`/api`, `/web`), TLS, etc.[^15][^5]

Évolution importante :

- Le **projet ingress‑nginx** (controller NGINX le plus répandu) est en fin de vie et passera en mode non maintenu courant 2026.[^16][^17]
- La **Gateway API** est le successeur officiel recommandé pour le trafic entrant et la gestion avancée L4/L7 (Gateways, HTTPRoutes, TCPRoutes, etc.).[^18][^19]
- Recommandation officielle : planifier une **migration** d’Ingress (surtout ingress‑nginx) vers Gateway API ou un autre contrôleur moderne.[^17][^12]

***

### Petits correctifs / rappels sur tes notes

- Corriger `kubelect` → `kubectl` partout (create secret, edit secret, scale, expose, etc.).[^8][^7]
- Ingress ne “meurt” pas complètement en 2026, mais l’implémentation **ingress‑nginx** devient non maintenue ; la tendance du projet Kubernetes est de pousser vers la Gateway API comme modèle futur.[^19][^16]

Si tu veux, le prochain pas peut être de transformer ces notes en fiche mémo A4 (commandes d’un côté, concepts de l’autre) ou en support de révision par chapitre.
<span style="display:none">[^20]</span>

<div align="center">⁂</div>

[^1]: https://www.scaleway.com/en/docs/kubernetes/reference-content/introduction-to-kubernetes/

[^2]: https://devopscube.com/kubernetes-architecture-explained/

[^3]: https://platform9.com/blog/kubernetes-enterprise-chapter-2-kubernetes-architecture-concepts/

[^4]: https://www.tigera.io/blog/key-kubernetes-concepts/

[^5]: https://kubernetes.io/docs/concepts/services-networking/service/

[^6]: https://www.mirantis.com/blog/kubernetes-cheat-sheet/

[^7]: https://www.almabetter.com/bytes/cheat-sheet/kubernetes

[^8]: https://kubernetes.io/docs/reference/kubectl/quick-reference/

[^9]: https://last9.io/blog/kubectl-commands-cheatsheet/

[^10]: https://spacelift.io/blog/kubernetes-cheat-sheet

[^11]: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/

[^12]: https://faun.pub/migrating-from-nginx-ingress-controller-to-kubernetes-gateway-api-using-ingress2gateway-c7e8cef212fa

[^13]: https://www.pomerium.com/blog/kubectl-cheat-sheet-with-examples

[^14]: https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/

[^15]: https://www.youtube.com/watch?v=ef6UJ5Pa3Dw

[^16]: https://www.qovery.com/blog/nginx-ingress-controller-end-of-maintenance-by-march-2026

[^17]: https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/

[^18]: https://kubernetes.io/docs/concepts/services-networking/gateway/

[^19]: https://www.linkedin.com/posts/yonah-dissen_kubernetes-k8s-ingress-activity-7394821813622607872-bRSe

[^20]: https://www.reddit.com/r/devops/comments/1ove34w/kubernetes_ingressnginx_is_retired_will_be/


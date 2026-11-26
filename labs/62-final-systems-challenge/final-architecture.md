# Lab 62 – Final Systems Challenge : Quote API

Étiquettes utilisées dans ce fichier :
- **[vérifié]** = construit et testé moi-même dans le Lab 52 (k3s mono-nœud sur ma VM).
- **[proposé]** = conception pour la production, non déployée.

Notes du Lab 52 : [../52-architecture/architecture-notes.md](../52-architecture/architecture-notes.md)

# Problèmes du système actuel

| # | Problème | Conséquence | Correction proposée |
|---|----------|-------------|---------------------|
| 1 | PostgreSQL tourne dans le **même conteneur** que l'application et écrit dans la couche du conteneur | Redémarrage du conteneur ou replanification du Pod = **toutes les citations perdues**. Impossible de mettre à l'échelle ou de mettre à jour l'app et la base séparément. | PostgreSQL dans un workload séparé avec son propre Service et un **PVC** **[vérifié]**, plus des sauvegardes hors du nœud **[proposé]** |
| 2 | **Un seul Pod**, une seule réplique | Un crash, un drain de nœud ou une mise à jour = interruption totale. Pas de mise à l'échelle horizontale. | Deployment applicatif sans état avec **3+ répliques** derrière un Service **[vérifié]**, réparties sur plusieurs nœuds **[proposé]** |
| 3 | **Pas de sondes readiness / liveness** | Le trafic arrive sur un Pod pas encore prêt ; un processus bloqué n'est jamais redémarré. | Readiness et liveness sur `/health` **[vérifié]**. Ne pas tester la base dans la liveness (une panne de la base ne doit pas redémarrer tous les Pods de l'app). |
| 4 | **Pas de requests / limits** | Un Pod peut consommer tout le CPU/RAM et faire tomber le nœud ; le scheduler ne peut pas placer les Pods correctement ; le HPA ne peut pas fonctionner. | Requests + limits sur chaque conteneur, ResourceQuota sur le namespace **[proposé]** |
| 5 | L'app utilise **Recreate** | Chaque déploiement = interruption ; une image cassée fait tomber tout le site. | **RollingUpdate** `maxUnavailable: 0`, `maxSurge: 1` + readiness ; `kubectl rollout undo` **[proposé]** (Recreate reste seulement pour la base unique, voir plus bas) |
| 6 | **Identifiants commités** dans le manifeste | Toute personne ayant accès au dépôt a le mot de passe, et il reste dans l'historique Git pour toujours. | Changer le mot de passe tout de suite. Utiliser `secretKeyRef` vers un Secret **[vérifié]**, créé hors de Git (External Secrets / Vault ou Sealed Secrets) **[proposé]** |
| 7 | **Un seul nœud, un seul disque, aucune sauvegarde testée** | Perte du nœud ou du disque = service arrêté **et** données perdues définitivement. | Cluster multi-nœuds, stockage répliqué, sauvegardes planifiées hors site et **restauration testée** **[proposé]** |

# Architecture de production

## Diagramme

Flèches pleines = trafic. Flèches pointillées = stockage / configuration / sauvegarde. Boîte dans une boîte = « tourne dans ».

```mermaid
flowchart TB
  U["Utilisateurs (navigateur)"] -- "HTTPS" --> LB["Load balancer / DNS [proposé]"]

  subgraph CL["Cluster Kubernetes : 3 nœuds control-plane + worker sur 3 hôtes différents [proposé]"]
    ING["Ingress (Traefik) + certificat TLS [proposé]"]
    SVC["Service quote-app ClusterIP [vérifié]"]
    subgraph N1["Nœud 1 (VM sur l'hôte A)"]
      A1["Pod quote-app [vérifié]"]
    end
    subgraph N2["Nœud 2 (VM sur l'hôte B)"]
      A2["Pod quote-app"]
      DB["Pod PostgreSQL primaire (StatefulSet) [proposé]<br/>(Lab 52 : Deployment + Recreate [vérifié])"]
    end
    subgraph N3["Nœud 3 (VM sur l'hôte C)"]
      A3["Pod quote-app"]
    end
    HPA["HPA 3→10 répliques + PDB minAvailable 2 [proposé]"]
    DSVC["Service quote-db [vérifié]"]
    PVC[("PVC sur stockage répliqué<br/>(Longhorn, 3 copies sur 3 nœuds) [proposé]<br/>Lab 52 : local-path, 1 copie [vérifié]")]
    SEC["Secret quote-db-secret [vérifié]<br/>synchronisé depuis Vault par External Secrets [proposé]"]
    MON["Prometheus + Grafana + alertes [proposé]"]
  end

  S3[("Stockage objet hors site (S3)<br/>sauvegarde complète chaque nuit + archivage WAL [proposé]")]

  LB --> ING --> SVC
  SVC --> A1
  SVC --> A2
  SVC --> A3
  A1 -- "SQL" --> DSVC
  A2 -- "SQL" --> DSVC
  A3 -- "SQL" --> DSVC
  DSVC --> DB
  DB -. "montage" .-> PVC
  DB -. "sauvegarde" .-> S3
  SEC -. "env" .-> DB
  SEC -. "DATABASE_URL" .-> A1
  HPA -. "met à l'échelle" .-> A1
  MON -. "collecte" .-> A2
```

## Composants

- **Deployment applicatif** – 3 répliques minimum, sans état, tag d'image = SHA Git construit et testé par la CI (Lab 30).
  `topologySpreadConstraints` place les répliques sur des nœuds différents. Requests/limits sur CPU et RAM.
- **Service + Ingress** – Service ClusterIP devant les Pods **[vérifié]** ; Ingress avec TLS pour les utilisateurs **[proposé]**.
  (Dans mon lab j'ai seulement utilisé un `kubectl port-forward` temporaire, qui va vers un seul Pod et n'est pas fait pour les utilisateurs.)
- **PostgreSQL** – un primaire dans un StatefulSet avec un PVC sur stockage répliqué. Mise à jour un Pod à la fois
  (deux PostgreSQL sur les mêmes fichiers de données = corruption).
- **Secrets** – les manifestes contiennent seulement `secretKeyRef` **[vérifié]**. Les vraies valeurs sont dans Vault
  (ou un gestionnaire de secrets cloud) et External Secrets Operator crée le Secret Kubernetes **[proposé]**. Rien de secret dans Git.
- **Sauvegarde / restauration** – sauvegarde complète chaque nuit + archivage WAL continu vers un stockage objet hors site
  (par ex. pgBackRest ou les sauvegardes de CloudNativePG). La restauration est testée chaque mois dans un namespace séparé **[proposé]**.
- **Infrastructure** – 3 nœuds sur 3 hôtes physiques différents (ou zones cloud) ; control plane k3s/etcd avec 3 serveurs ;
  nœuds reconstruits à partir du code (Ansible/Terraform), manifestes dans Git (GitOps).

## Frontières de panne

| Panne | Ce qui se passe | Récupéré par |
|---|---|---|
| Un Pod de l'app plante | Le Service arrête d'envoyer du trafic (readiness), le Deployment crée un nouveau Pod, les 2 autres répliques continuent. **Pas d'interruption.** | Contrôleur ReplicaSet, kubelet **[vérifié dans les Labs 42/52]** |
| Le Pod de la base plante | Lectures et écritures échouent ~1 min, le nouveau Pod monte le **même PVC**, les données sont toujours là. | Contrôleur StatefulSet/Deployment + PVC **[vérifié dans le Lab 52 : la citation a survécu au remplacement du Pod de la base]** |
| Perte d'un nœud / d'une VM | App : les répliques sur les autres nœuds continuent. Base : le Pod est replanifié sur un autre nœud et utilise une copie du volume (quelques minutes d'interruption de la base). | Contrôleur de cycle de vie des nœuds + scheduler + stockage répliqué **[proposé]** |
| Disque / stockage corrompu, ou données supprimées par erreur | La réplication copie aussi l'erreur. **Seule une sauvegarde aide.** | Restauration depuis la sauvegarde hors site (point-in-time avec WAL) **[proposé]** |
| Perte de tout le cluster / du site | Reconstruire les nœuds depuis le code, redéployer les manifestes depuis Git, restaurer la base depuis S3. | IaC + GitOps + sauvegardes **[proposé]** |

**Disponibilité ≠ récupération des données :** les répliques et un PVC gardent le service **disponible** quand un Pod
meurt. Ils ne protègent pas les **données**. Un PVC n'est pas une sauvegarde : dans le Lab 52 c'était un dossier sur
le disque d'une seule VM, avec la politique de récupération `Delete`. Trois répliques sur un seul nœud meurent quand
même avec ce nœud. Pour récupérer les données il faut une copie **en dehors** du nœud/cluster et une restauration
réellement testée.

# Stratégie opérationnelle

- **Mise à l'échelle :** l'app est sans état, donc le HPA ajoute des répliques quand le CPU > 70 % (3 → 10). Les
  requests/limits rendent cela prévisible. La base ne se met pas à l'échelle de cette façon : limiter les connexions
  par Pod (taille du pool) et ajouter PgBouncer ; agrandir la base verticalement ou ajouter des répliques en lecture plus tard.
- **Mises à jour sûres :** la CI (Lab 30) lance les tests et un smoke test du conteneur, puis publie une image taguée
  avec le SHA Git. RollingUpdate avec `maxUnavailable: 0` + readiness : une mauvaise version ne devient jamais Ready,
  donc les anciens Pods continuent à servir. Je surveille `kubectl rollout status`, le taux d'erreurs et la latence ;
  si c'est mauvais, `kubectl rollout undo deployment/quote-app`.
  **Le rollback change seulement l'image de l'app. Il ne restaure pas le contenu de la base et n'annule pas une
  migration de schéma.** Donc : sauvegarde avant une migration, et migrations rétrocompatibles (expand → deploy → contract).
- **Détection des pannes :** sonde readiness (retire le Pod du Service), sonde liveness (redémarre un conteneur bloqué),
  alertes Prometheus sur le taux de 5xx, la latence, les redémarrages de Pods, les Pods non Ready, un nœud NotReady,
  l'usage disque > 80 %, les connexions à la base, et **l'âge de la dernière sauvegarde réussie**.
- **Contrôleurs de récupération :** le kubelet redémarre les conteneurs en échec ; ReplicaSet/Deployment et
  StatefulSet recréent les Pods ; le contrôleur de cycle de vie des nœuds marque un nœud NotReady et évince ses Pods ;
  le scheduler les place sur des nœuds sains ; le HPA ajuste le nombre de répliques ; le PDB garde 2 Pods de l'app
  pendant la maintenance d'un nœud.
  **Ce que les contrôleurs ne gèrent pas :** données perdues ou corrompues (il faut sauvegarde/restauration), hôte ou
  cluster mort (il faut reconstruire l'infrastructure), identifiants divulgués (il faut les changer).

# Point le plus faible

**Le primaire PostgreSQL unique.** Toutes les répliques de l'app en dépendent. Si son nœud meurt, les écritures
s'arrêtent jusqu'à ce que le Pod soit déplacé et le volume rattaché (des minutes, pas des secondes). Avec 10× plus
de trafic, c'est aussi la première chose qui casse (trop de connexions, requêtes lentes), bien avant l'app sans état.

**Compromis :** je garde un seul primaire parce que c'est beaucoup plus simple à exploiter et à comprendre qu'un
cluster haute disponibilité (Patroni / CloudNativePG avec un standby synchrone). Le prix : quelques minutes
d'interruption en cas de panne de nœud, et une fenêtre de perte de données (RPO) égale au délai d'archivage WAL.
Étape suivante : ajouter une réplique standby avec basculement automatique, ou utiliser un PostgreSQL managé.

## Optionnel : ce que je surveillerais en premier avec 10× plus de trafic

Connexions et latence des requêtes de la base, puis le CPU de l'app (HPA), puis la latence p95 et les 5xx à l'Ingress.

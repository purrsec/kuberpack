# Format du manifeste Kuberpack (`kuberpack.yaml`)

Ce document décrit la spécification du fichier de configuration compact `kuberpack.yaml`, conçu pour déclarer un projet complet (services applicatifs, bases de données, politiques réseau) de manière lisible, sans boilerplate Kubernetes ni manipulation manuelle de manifests Flux.

---

## 1. Philosophie et objectifs

L'ambition de Kuberpack est d'offrir une **expérience PaaS fluide** (type Railway / Coolify) tout en conservant une **architecture 100 % GitOps et sans UI lourde** :

- **Source de vérité unique pour l'humain :** Un seul fichier YAML compact (`kuberpack.yaml`) décrit l'architecture souhaitée pour un projet.
- **Zéro friction Kubernetes :** Le développeur n'écrit ni `Deployment`, ni `Service`, ni `Ingress`, ni `HelmRelease`, ni `NetworkPolicy`, ni `Kustomization`.
- **Compilateur déterministe :** Le control plane Kuberpack prend ce manifeste en entrée et compile l'arborescence GitOps complète consommée par Flux CD.
- **Sécurité et secrets hors Git :** Les clés de secrets nécessaires sont déclarées sous forme de références ; aucune valeur sensible ne transite par Git ou SQLite.

---

## 2. Exemple de référence

```yaml
# kubernetes/vps/projects/mitame/kuberpack.yaml
project: mitame
namespace: mitame

services:
  site:
    type: stateless
    repository: pepe/site-2025
    port: 8080
    hostname: mitame.host.bzh
    healthcheck: /healthz
    replicas: 1

  umami:
    type: stateless
    repository: pepe/umami
    port: 8080
    hostname: umami.host.bzh
    secrets:
      - UMAMI_APP_SECRET

addons:
  postgres:
    engine: cnpg
    database: umami
    backup:
      retention: 30d

policies:
  defaultDeny: true
  internet: true
  peers:
    - postgres
```

---

## 3. Spécification détaillée des champs

### 3.1. Métadonnées du projet

| Champ | Type | Requis | Description |
|---|---|---|---|
| `project` | string | Oui | Identifiant unique du projet (utilisé pour les dossiers GitOps et le nommage des ressources). |
| `namespace` | string | Non | Namespace Kubernetes cible. Par défaut égal au nom du `project`. |

---

### 3.2. Section `services`

Chaque entrée de la table `services` définit une application exécutable.

```yaml
services:
  <nom-du-service>:
    type: stateless          # type de workload (stateless par défaut)
    repository: <owner/repo> # dépôt Git Forgejo/GitHub source
    branch: main             # branche dont les pushes deviennent la production
    strategy: auto           # auto | uv | railpack
    port: 8080               # port d'écoute HTTP du conteneur (défaut : 8080)
    hostname: <fqdn>         # nom d'hôte public configuré sur l'Ingress
    healthcheck: /healthz    # chemin HTTP utilisé pour la liveness/readiness probe (défaut : /)
    replicas: 1              # nombre d'instances (défaut : 1)
    secrets:                 # liste des clés de secrets Infisical à synchroniser
      - API_KEY
    secret_env: prod         # environnement Infisical des secrets (défaut : prod)
    env:                     # variables d'environnement statiques (optionnel)
      NODE_ENV: production
    build:                   # options spécifiques de build Railpack (optionnel)
      root_directory: ""     # sous-dossier en cas de monorepo
      build_command: ""      # commande personnalisée de build front/asset
      start_command: ""      # commande de démarrage (défaut : détectée par Railpack)
    image: <image@digest>    # lance une image publiée au lieu de compiler
    resources:               # la taille du service (optionnel)
      requests: { cpu: 250m, memory: 512Mi }
      limits: { cpu: "1", memory: 1Gi }
    volumes:                 # les volumes du service (optionnel)
      - name: data          # un volume sans taille est temporaire
        path: /data
        size: 1Gi           # un volume avec une taille est un disque
    writable_root: true      # l'application écrit dans sa propre racine
    run_as_root: true        # l'application tourne en root
    capabilities:            # les capabilities que l'application a besoin
      - CHOWN
    startup_budget: 600      # secondes pour démarrer (défaut : 600)
```

#### `startup_budget` : le temps de démarrage

Une application qui met trois minutes à démarrer (une JVM ✗) se fait tuer
par la sonde de démarrage avant d'avoir fini, redémarre, et tourne en
boucle. Le manifeste dit combien de temps elle a le droit.

```yaml
services:
  stirling:
    type: stateless
    image: docker.io/stirlingtools/stirling-pdf@sha256:10164ffe...
    port: 8080
    startup_budget: 600
```

#### La capacité du nœud

Un cluster qui n'a pas assez de mémoire ne tombe pas proprement : le noyau
commence par tuer le plus gros processus, et ce n'est jamais celui que
l'utilisateur croit. Le compilateur refuse donc un projet qui ne tient pas
dans le nœud, en disant combien il faut et combien il y a.

La mémoire du nœud se déclare dans la plateforme
(`KUBERPACK_NODE_MEMORY=3916Mi`). Le contrôle regarde **tous** les projets
de la plateforme, pas un à la fois : c'est la somme qui tue un cluster.

Un projet qui est déjà déployé n'est jamais « refusé » — il tourne. Seul un
nouveau projet peut l'être, et les autres continuent à se déployer.

#### `image` : une application tierce

Une application qui n'est pas la nôtre n'est pas compilée par la plateforme :
le manifeste dit quelle image publiée lancer, épinglée par digest. Il n'y a
ni construction, ni webhook, ni écriture dans le dépôt des auteurs, ni statut
de commit.

```yaml
services:
  stirling:
    type: stateless
    image: docker.io/stirlingtools/stirling-pdf@sha256:10164ffe...
    port: 8080
    hostname: stirling.exemple.bzh
    healthcheck: /
```

#### `volumes` : une base de données qui est un fichier

Un volume sans taille est un volume temporaire : il meurt avec le pod. Un
volume avec une taille est un disque : la demande est écrite avec le service,
et les données survivent au pod. C'est la primitive d'une base SQLite.

```yaml
services:
  api:
    type: stateless
    repository: owner/api
    volumes:
      - name: data
        path: /data
        size: 2Gi
    env:
      DATABASE_PATH: /data/app.db
```

#### `writable_root`, `run_as_root`, `capabilities`

Toutes les images publiées ne sont pas faites pour un système de fichiers en
lecture seule et pour un utilisateur sans privilège. Une image qui a un
système d'init (Stirling-PDF, par exemple) écrit dans son propre système de
fichiers, change le propriétaire de ses fichiers et attend d'être root.

La plateforme est stricte par défaut (racine en lecture seule, toutes les
capabilities retirées, utilisateur `nobody`). Le manifeste n'obtient que ce
qu'il demande, service par service.

#### Types de services supportés :
- `stateless` (par défaut) : Workload HTTP long (API, site SSR, SPA servie par Caddy via Railpack). Déployé via le chart Helm `stateless` Kuberpack.
- `worker` (futur) : Tâche de fond non exposée publiquement (consommateur de files, cron/daemon). **Pas encore supporté** : le compilateur refuse un manifeste qui le déclare.

---

### 3.3. Section `addons`

Les `addons` sont des dépendances d'infrastructure managées automatiquement pour le projet (pas de code source associé).

```yaml
addons:
  postgres:
    engine: cnpg             # moteur PostgreSQL (CloudNativePG)
    database: umami          # nom de la base de données créée
    plan: small              # taille : tiny, small (1 Gio) ou medium (10 Gio)
    version: "16"            # version de la base (majeure) : celle du catalogue
    params:                  # surcharge du plan
      instances: 2
      storage: 20Gi
    backup:
      retention: 30d         # durée de rétention des sauvegardes (CNPG retentionPolicy)
```

`engine: cnpg` et `engine: valkey` sont supportés : le compilateur refuse tout
autre moteur. `plan` choisit une taille du catalogue de la plateforme, `params`
surcharge ce que le plan contient (`instances`, `storage`, `cpu`, `memory`). Un
plan qui n'existe pas est refusé.

`version` est la version majeure de la base (par exemple `16` pour PostgreSQL).
C'est elle qui choisit l'image : une PostgreSQL 14 et une PostgreSQL 16 ne
partagent pas leur répertoire de données. Le catalogue ne tient que les
versions qu'il a epinglées : une version qu'il ne connait pas est refusée à la
compilation, la plateforme ne devine pas d'image.

Les images des add-ons sont épinglées par digest, comme les images des
applications : une image qui n'est pas épinglée est une erreur de compilation.

Une image tierce attend parfois une commande : ntfy veut `serve`, par
exemple. Le manifeste la declare.

```yaml
services:
  ntfy:
    image: docker.io/binwiederhier/ntfy:v2.32.0
    command: [serve]
```

Une base de donnees qui est un fichier (SQLite, par exemple) est un
**volume** : il n'y a rien a lancer, et rien a atteindre.

```yaml
addons:
  data:
    engine: volume            # le type du catalogue est "sqlite"
    path: /data               # ou l'application trouve son fichier
```

Le disque est cree par l'addon, et monte dans l'application. La reclamation
porte le nom du projet et de l'addon : deux applications d'un meme projet
n'ont pas le meme disque.

`backup.s3` nomme l'add-on de stockage objet du projet (par exemple
`rustfs`) : la base est sauvegardée vers ce stockage, avec les identifiants
référencés et jamais écrits.

`backup.externalS3` sauvegarde vers un stockage objet **externe** au projet
(endpoint opéré par l'infrastructure, bucket préexistant) :

```yaml
    backup:
      retention: 30d
      externalS3:
        endpoint: https://s3.example.test
        destinationPath: s3://backups/demo/postgres
        secret: garage-backup        # Secret du namespace (clés accessKeyId/secretAccessKey)
        infisicalKeys: [backup-access-key-id, backup-secret-access-key]
        egressCIDRs: ["203.0.113.10/32"]   # destinations ipBlock autorisées, port 443
```

`secret` nomme le Secret Kubernetes qui porte les identifiants. Si
`infisicalKeys` est fourni (exactement deux noms : `[accessKeyId,
secretAccessKey]` dans Infisical), le compilateur écrit l'`InfisicalStaticSecret`
qui le synchronise depuis le chemin Infisical de la plateforme ; sinon le
Secret est supposé préexister. Les `egressCIDRs` sont déclarés explicitement
parce qu'une NetworkPolicy ne filtre pas un nom DNS : à mettre à jour quand
l'adresse de l'endpoint change. `backup.s3` et `backup.externalS3` sont
mutuellement exclusifs.

> **CloudNativePG 1.27 et plus :** les binaires `barman-cloud-backup` ne sont
> plus dans l'image de l'opérateur. La sauvegarde passe par un **plugin** :
> `spec.plugins`, avec `isWALArchiver: true`. La configuration
> `spec.backup.barmanObjectStore` ne doit plus être présente en même temps :
> l'opérateur refuse les deux ensemble (`isWALArchiver` : « This cannot be
> enabled if the `.spec.backup.barmanObjectStore` configuration is present »).
>
> Dans la 1.30, le plugin barman tourne en **conteneur additionnel** dans le
> pod de l'instance, et l'opérateur lui parle par une socket
> (`PLUGIN_SOCKET_DIR`). Si l'opérateur ne le charge pas, il dit
> « Unknown plugin: '%s'. This may be caused by the plugin not being loaded
> correctly by the operator ».
>
> L'opérateur se configure avec la variable **`INCLUDE_PLUGINS`** (elle
> remplit `includePlugins` dans sa configuration). Une valeur que
> l'opérateur n'arrive pas à lire est **silencieusement ignorée** : la
> configuration reste vide et le plugin est « inconnu », sans autre
> message.
>
> **Comment le plugin est trouvé** (lu dans le code de l'opérateur 1.30,
> `internal/cnpi/plugin/repository` et `.../client`) : l'opérateur ne
> charge pas une image. Il scanne un **répertoire de sockets unix**
> (`/plugins`, le `pluginSocketDir` de sa configuration) et enregistre
> chaque fichier comme un plugin, sous le **nom du fichier**. Le nom
> demandé par `INCLUDE_PLUGINS` doit donc correspondre à une socket de ce
> répertoire, sinon : « Unknown plugin ».
>
> Cette socket est créée par le **conteneur additionnel** du pod de
> l'instance (le plugin est repéré par un **label**, « plugin name label
> is empty »). C'est donc le nom du plugin — et lui seul — qui manque à
> l'appel : le nom du socket, le nom du label et le nom de
> `spec.plugins[].name` doivent être le même.
>
> C'est le dernier maillon de `backup.s3`, et il dépend de la version de
> l'opérateur que la plateforme installe : la plateforme doit déclarer
> l'opérateur **et** son plugin, avec la même version.
>
> **Le plugin** (`cloudnative-pg/charts`, chart `plugin-barman-cloud`) est un
> Deployment autonome, dans le namespace de l'opérateur, dont le Service
> porte le label `cnpg.io/pluginName: barman-cloud.cloudnative-pg.io`.
>
> **La destination** est une ressource de son propre, `ObjectStore`
> (`barmancloud.cnpg.io/v1`), qui porte la configuration barman *et* la
> `retentionPolicy` comme frère. Le cluster la nomme par
> `spec.plugins[].parameters.barmanObjectName`.
>
> **Le bucket** doit exister avant la première sauvegarde : sur AWS, barman
> attend qu'il apparaisse ; sur un autre stockage objet, il échoue
> simplement (`NoSuchBucket`). C'est une incompatibilité d'API que la
> documentation du plugin signale elle-même. La plateforme crée donc le
> bucket, par une tâche quotidienne : un stockage effacé le perd, et
> personne ne s'en aperçoit sinon. Un `backup.s3` qui ne nomme aucun add-on du
projet, ou un add-on qui ne parle pas S3, est refusé.

Les identifiants d'un add-on qui en a besoin naissent **dans le cluster** : un
Job écrit le secret, le Role qui l'y autorise est dans le dépôt, le secret
jamais. Le Job est idempotent : le mot de passe ne change pas sous les pieds
des applications.

Un projet qui détient une base n'est pas supprimé en silence : le moteur écrit
le Job qui vide la base (`dump.yaml`), la suppression est refusée, et
`kuberpack project delete --force` passe outre.

---

### 3.4. Section `policies`

Déclare les contraintes de sécurité et de filtrage réseau via Kubernetes `NetworkPolicy`.

```yaml
policies:
  defaultDeny: true          # isole les services du projet (défaut : true)
  internet: true             # autorise (true) ou bloque (false) l'accès sortant vers le web
  peers:                     # liste des services ou addons locaux joignables
    - postgres
```

- **`defaultDeny`** : isole les services du projet ; activé par défaut, `false` est refusé.
- **`internet`** : autorise HTTP/HTTPS vers Internet lorsqu’il vaut `true`. Il vaut **false par défaut** pour un projet.
- **`peers`** : liste héritée des voisins locaux autorisés. Chaque peer doit être **un service ou un addon du projet** : le compilateur refuse un nom inconnu ou un voisin d’un autre projet. Une connexion entre services est limitée au port de la cible et à la direction déclarée.

La liste peut être précisée par service : `services.web.peers: [api]` autorise
`web` à joindre `api`. `services.api.peers: []` n’autorise aucune connexion
inverse et n’hérite pas de `policies.peers`. `addons: [cache]` autorise également
l’accès au cache déclaré. Voir [les garanties et limites réseau](security.md).

---

## Secrets Infisical par projet

Sans bloc `infisical`, un projet utilise le projet, le chemin et l'identité
Infisical de la plateforme. C'est le mode historique, partagé entre projets.

Un projet peut déclarer sa propre frontière :

```yaml
infisical:
  project_id: <uuid-du-projet-infisical>
  auth_ref: <nom-de-l-InfisicalAuth>
  path: /projects/mon-projet
```

L'administrateur crée le projet et l'identité Infisical, accorde à l'opérateur
l'accès au projet et crée l'`InfisicalAuth` correspondante dans le namespace
`infisical`. Kuberpack ne fait que référencer ces valeurs dans
l'`InfisicalStaticSecret` ; il ne détient aucun jeton d'administration
Infisical et ne lit aucune valeur. `project_id` et `auth_ref` vont ensemble ;
le chemin doit être absolu et sans traversée. Le nom de l'`auth_ref` doit être
un label DNS.

Ce mode permet une isolation réelle des secrets entre projets. Le mode partagé
reste le défaut pour ne pas casser les manifestes existants ; il ne protège pas
un projet d'un autre auteur de manifeste.

Le bloc est **obligatoire par défaut** dès qu'un service déclare des clés.
`auth_ref` et `path` peuvent être omis : ils sont dérivés du projet
(`kuberpack-<projet>`, `/projects/<projet>`) et un manifeste ne peut pas
référencer l'identité ou le chemin d'un autre projet. L'administrateur doit
créer le projet et l'identité Infisical correspondants. Pour un développement
local uniquement, `kuberpack install --allow-shared-secrets` réautorise le
projet partagé.

## 4. Séparation stricte des responsabilités

Kuberpack impose une séparation étanche entre ce qui est sous le contrôle de l'humain et ce qui relève de l'automatisation du control plane :

| Responsabilité | Propriétaire | Emplacement |
|---|---|---|
| **Intention & Architecture** (services, ports, hostnames, addons, règles réseau, liste des clés de secrets) | **Humain** (ou wizard CLI) | `projects/<projet>/kuberpack.yaml` |
| **Artefacts d'exécution** (tags immuables d'images `sha-…@sha256:…`, digests vérifiés, branche de suivi `track`) | **Control plane Kuberpack** | `projects/<projet>/<service>/values.yaml` |
| **Synchronisation d'infrastructure** | **Flux CD** | Cluster de production |

### Règles d'or :
1. **Le développeur n'écrit jamais de SHA ou de digest d'image** dans `kuberpack.yaml`.
2. **Le compilateur ne réécrit jamais `image` ni `track`** lorsqu'il régénère les manifests d'un service existant : les versions publiées sont préservées.
3. Un service déclaré dont l'image n'a pas encore été construite par Kuberpack reste présent dans GitOps mais n'est **pas activé dans Flux** tant que le premier build n'a pas réussi.

---

## 5. Ce que génère le compilateur Kuberpack

Lorsqu'un manifeste `kuberpack.yaml` est soumis (via l'API `POST /api/v1/projects` ou via la CLI) :

```
kuberpack.yaml (humain)
       │
       ▼
[ Compilateur Kuberpack ]
       │
       ├──▶ projects/<p>/namespace.yaml              (Namespace du projet)
       ├──▶ projects/<p>/<service>/helmrelease.yaml   (référence chart stateless)
       ├──▶ projects/<p>/<service>/values.yaml        (port, host, probes, replicas, env, peers, secrets ref)
       ├──▶ projects/<p>/<service>/kustomization.yaml (ressources du service)
       ├──▶ projects/<p>/<service>/secret.yaml        (CR InfisicalStaticSecret, si le service déclare des secrets)
       ├──▶ projects/<p>/postgres/database.yaml        (CR Cluster CloudNativePG)
       └──▶ projects/<p>/kustomization.yaml           (kustomization parent activant les services pinnés)
```

1. **`HelmRelease` + `values.yaml` :** Utilise le chart Helm `stateless` officiel de Kuberpack avec Ingress Traefik, annotations ExternalDNS IPv6, probes, `replicas`, `env`, et `envFrom` raccordé au Secret généré.
2. **Namespace :** le projet crée son namespace (`namespace` du manifeste, ou le nom du projet) et toutes ses ressources y vivent : `HelmRelease`, `Cluster` CNPG, Secret applicatif.
3. **Ressource `Cluster` CNPG :** Instancie la base PostgreSQL avec son pooler, ses credentials automatiques et la rétention déclarée.
4. **`NetworkPolicy` :** Traduit `policies.peers` et `policies.internet` en règles d'isolation Pod réseau natives. `policies.defaultDeny: false` désactive la NetworkPolicy du service.
5. **`InfisicalStaticSecret` :** Branche la synchronisation des secrets depuis l'instance Infisical du homelab vers un Kubernetes Secret `app-<service>` (sans que les valeurs en clair ne transitent par Kuberpack). L'objet généré est nommé `app-<projet>-<service>` pour que deux projets puissent déclarer un service du même nom.

### Une application tierce

Le code n'a pas besoin d'être dans un dépôt que vous possédez. Un dépôt écrit
avec son URL pointe vers la forge qui l'héberge :

```yaml
services:
  miniflux:
    repository: https://github.com/miniflux/v2   # la forge est dans l'URL
    branch: main
    port: 8080
    healthcheck: /healthcheck
    build:
      build_command: make miniflux
      start_command: miniflux
```

Trois choses se passent alors :

- la forge de l'URL est utilisée pour lire le dépôt (en anonyme pour un dépôt
  public : le jeton de la plateforme ne vaut rien là-bas) ;
- le webhook ne peut pas être posé — le dépôt n'est pas à vous — mais ce n'est
  pas une erreur : l'application est déployée quand même, et un push sur le
  manifeste la reconstruit ;
- l'image est publiée dans le registre **de la plateforme**, sous le nom de
  l'application : le code vient d'ailleurs, l'image reste chez vous.

Kuberpack ne résout pas les dépendances Python d'un dépôt tiers : le build
résout lui-même ce qui manque (comme le fait `npm install`). Le verrou de
votre dépôt, s'il existe, est utilisé tel quel.

### Une image publiée, sans code du tout

Une application tierce peut aussi n'être qu'une image déjà publiée. Le
manifeste suffit alors, sans dépôt et sans build :

```yaml
project: ntfy
namespace: ntfy

addons:
  data:
    engine: volume
    path: /var/lib/ntfy

services:
  ntfy:
    type: stateless
    image: docker.io/binwiederhier/ntfy:v2.32.0
    command: ["/usr/bin/ntfy", "serve"]
    port: 80
    hostname: ntfy.example.org
    healthcheck: /v1/health
```

Trois détails comptent :

- `command` est la commande **complète** : le premier élément est le
  binaire, les suivants ses arguments. Une image dont l'entrée par défaut
  ne convient pas se lance ainsi.
- `engine: volume` monte un disque à l'endroit où l'application écrit son
  fichier. C'est la façon de déployer une base qui est un fichier (SQLite)
  sans base à installer.
- `healthcheck` est le chemin interrogé par l'ingress : l'application n'est
  servie qu'une fois qu'elle répond.

### Le dépôt applicatif est une source de code

Le code d'un projet **ne vit pas dans le dépôt GitOps**. Le dépôt GitOps (le
« dépôt de déploiement ») ne contient que la configuration ; le code vit dans
ses propres dépôts, un par application.

Kuberpack n'a rien à faire dans le dépôt applicatif :

- il ne le crée pas (c'est le rôle du développeur) ;
- il n'y écrit **aucun fichier** (pas de `Procfile`, pas de `kuberpack.yaml`,
  pas de fichier de plateforme) ;
- il n'y pousse jamais de commit.

Il le clone pour construire, il y pose un webhook pour savoir quand le
développeur pousse, et c'est tout. Le jeton dont Kuberpack a besoin sur un
dépôt applicatif est un jeton de **lecture** plus le droit de poser un
webhook : pas d'écriture de code.

```yaml
# Le dépôt GitOps : la déclaration
project: boutique
services:
  cornichons:
    repository: kuberpack/cornichons   # un dépôt applicatif, ailleurs
    branch: main
    hostname: cornichons.example.org
```

Le chemin d'un push, de bout en bout :

```
développeur                Forgejo                 Kuberpack              Flux
     │  push sur le dépôt applicatif                  │                    │
     ├────────────────────►│                         │                    │
     │                    ├─ webhook ──────────────►│ build (Railpack)    │
     │                    │                         ├─ digest épinglé ────►│
     │                    │                         │   (commit GitOps)   │
     │                    │                         │                    ├─ apply
```

Le temps entre le push et l'application qui répond, mesuré : **~50 s de build
et ~25 s de déploiement** (le build est mis en cache par commit).

### Le cycle complet

Le manifeste vit dans le dépôt GitOps, à
`kubernetes/vps/projects/<projet>/kuberpack.yaml`. Kuberpack y pose un
webhook : **un push sur ce dépôt recompile les projets touchés**.

```
développeur            Forgejo              Kuberpack             Flux
     │                    │                     │                   │
     │ édite le manifeste│                     │                   │
     ├───── push ────────►│                     │                   │
     │                    ├─ webhook ─────────►│                   │
     │                    │                     │ compile            │
     │                    │                     ├─ push GitOps ─────►│
     │                    │                     │                     ├─ apply
```

Le manifeste est lu depuis le dépôt et **jamais réécrit** : les commentaires
du développeur survivent, et le contrôleur de version fait foi. Le statut de
commit.publish sur le push (`1 project(s) compiled`, ou l'erreur de
compilation) dit au développeur si son manifeste est valide.

`POST /api/v1/projects` reste disponible : c'est la même compilation, avec
le manifeste fourni par l'API. Les deux chemins écrivent la même chose.

Un push qui supprime un manifeste supprime le projet : l'app, son webhook et
son secret disparaissent.

### Consommer un addon

Un service déclare les addons qu’il utilise :

```yaml
services:
  site:
    repository: pepe/site
    addons:
      - postgres
      - cache
```

Le service reçoit alors l’environnement de ces addons (`DATABASE_URL`,
`VALKEY_URL`) et peut les joindre : la `NetworkPolicy` du projet les autorise.
La valeur d’un secret ne transite jamais par Kuberpack : seul le
`secretKeyRef` est écrit.

Un addon qui n’est pas déclaré dans le projet est **refusé**.

### Ce que fait la compilation

Pour chaque service qui déclare un `repository`, la compilation :

1. écrit les artefacts GitOps du service ;
2. inscrit l'app (`<projet>-<service>`), sa clé HMAC et son webhook Forgejo ;
3. enfile le premier build.

Le `values.yaml` est **régénéré** à chaque compilation : le manifeste est la
source de vérité du runtime. Seuls l'`image` et le `track` épinglés par le
control plane sont conservés — un changement de hostname, de `replicas` ou
d'`env` dans le manifeste se répercute donc sur le déploiement, sans rebuild.

Un service qui quitte le manifeste perd son app, son webhook et son secret.

### Flux : un `Kustomization` par arbre

Les projets vivent dans `kubernetes/vps/projects`, les apps historiques dans
`kubernetes/vps/apps`. Flux a besoin d**un `Kustomization` par arbre** : sans
un second `Kustomization` sur `./kubernetes/vps/projects`, un projet compilé
n'est jamais appliqué.

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infra-homelab-projects
  namespace: flux-system
spec:
  interval: 1m
  path: ./kubernetes/vps/projects
  prune: true
  sourceRef:
    kind: GitRepository
    name: infra-homelab
```

### Le compilateur refuse ce qu'il ne sait pas faire

Un manifeste est parsé **strictement** : un champ inconnu est une erreur, pas un
no-op silencieux. Le compilateur refuse explicitement :

| Refus | Raison |
|---|---|
| champ inconnu (`publish_directory`, …) | il n'existe pas de implémentation ; le champ serait ignoré en silence |
| `type` autre que `stateless` | le type `worker` n'existe pas encore |
| `engine` d'addon autre que `cnpg` | seul CloudNativePG est supporté |
| `backup.s3` | le profil de stockage S3 n'est pas décrit |
| `peers` qui ne désigne ni un service ni un addon du projet | la règle n'aurait aucun effet |
| `strategy` hors `auto`/`uv`/`railpack` | stratégie inconnue |
| `repository` qui n'est pas `owner/name` | le dépôt serait introuvable |

---

## 6. Expérience Développeur (CLI & Workflows)

Pour manipuler ce format sans manipulation de fichiers manuelle, la CLI fournit un assistant texte interactif :

```bash
# Lance un wizard interactif (prompts texte simples, aucune interface graphique)
kuberpack project create

# Simule la compilation et affiche le diff GitOps produit sans écrire
kuberpack project create --dry-run

# Supprime proprement un projet (retrait du parent Flux, suppression des dossiers et pruning)
kuberpack project delete --project mitame
```

## L'image d'un service tiers

Un service peut nommer une image publiée au lieu d'un dépôt à compiler.
C'est ainsi qu'une application de quelqu'un d'autre est déployée : la
plateforme n'écrit jamais dans le dépôt de ses auteurs, et ne compile
jamais ce qu'ils publient.

L'image peut être nommée par son tag. La plateforme la résout au moment
de la compilation : le service du registre donne un jeton, le manifeste
est lu, et son digest est écrit dans le fichier généré.

```yaml
services:
  stirling:
    type: stateless
    image: docker.io/stirlingtools/stirling-pdf:1.0.1
```

Le manifeste garde le tag : c'est la source de vérité, elle n'est jamais
réécrite. Le digest vit dans le fichier généré, comme le digest d'une
image construite. La plateforme n'échappe que ce qu'elle sait résoudre :
une image qu'elle ne trouve pas fait échouer la compilation, elle n'est
jamais devinée.

```bash
kuberpack project create --project stirling \
  --image docker.io/stirlingtools/stirling-pdf:1.0.1 \
  --port 8080 --hostname stirling.example.org
```

## Immich (images tierces + base + cache + volume)

Le cas complet : deux images publiées (serveur + machine learning), une
base PostgreSQL, un cache Valkey, un disque pour les photos, et les
variables qui les relient. Les add-ons donnent `DATABASE_URL` (référence
vers le Secret `<projet>-<addon>-app` généré par CloudNativePG, clé `uri`
du catalogue) et `VALKEY_URL` (l'URL du service de cache,
`valkey://<projet>-<addon>:6379`) ; le service n'a plus qu'à les consommer
comme des variables ordinaires. Les variables du manifeste priment sur
celles des add-ons.

```yaml
project: photos

policies:
  defaultDeny: true
  # Le machine learning télécharge ses modèles au démarrage.
  internet: true

services:
  server:
    type: stateless
    image: ghcr.io/immich-app/immich-server:release
    port: 2283
    hostname: photos.example.org
    env:
      DB_DATABASE_NAME: immich
      REDIS_DBINDEX: "0"
    command: [start.sh]
    volumes:
      - name: upload
        path: /data
        size: 10Gi
    startup_budget: 120
    addons: [photos-db, photos-cache]
    # Le serveur joint le machine learning sur son port.
    peers: [ml]
  ml:
    type: stateless
    image: ghcr.io/immich-app/immich-machine-learning:release
    port: 3003
    # Chaque service a un hostname : le compilateur refuse un service
    # sans nom public. Le trafic interne passe par le DNS du cluster,
    # pas par ce nom.
    hostname: ml.photos.example.org
    startup_budget: 180

addons:
  photos-db:
    engine: cnpg
    database: immich
    owner: immich
  photos-cache:
    engine: valkey
    plan: small
```

Trois règles à retenir :

- **Chaque service a un hostname**, même interne. L'ingress est créé,
  mais `server` joint `ml` par le DNS du cluster
  (`ml.photos.svc.cluster.local:3003`, ou `ml.photos` en forme courte),
  jamais par le hostname. `peers: [ml]` ouvre la NetworkPolicy du
  serveur vers le port du service pair ; sans lui, le `defaultDeny` du
  projet coupe la connexion.
- **Les noms exacts attendus par Immich viennent de sa documentation,
  pas d'ici.** Kuberpack injecte `DATABASE_URL` et `VALKEY_URL` ; le
  reste (`DB_HOSTNAME`, `DB_PASSWORD`, …) se mappe avec `env:` pour les
  valeurs littérales et `secrets:` pour les clés Infisical injectées sous
  le même nom. `DB_DATABASE_NAME` et `REDIS_DBINDEX` ci-dessus sont un
  exemple : vérifiez-les contre la version d'Immich que vous déployez.
- **Le healthcheck doit répondre 2xx/3xx** sur le port du service (`/`
  par défaut) : la sonde de démarrage bloque la livraison sinon. Le
  serveur Immich sert son interface sur `/` ; pour un service sans
  endpoint HTTP, réglez ce champ avant de déployer.

Le volume avec une taille est un disque : sa réclamation est écrite à côté
du service, les données survivent au pod. Le budget de démarrage devient
une sonde (`(120+1)/2` essais) et allonge le délai du HelmRelease ; une
image déjà épinglée par digest (`image@sha256:...`) est reprise telle
quelle, sans appel réseau.

### Mettre à jour une image tierce

`kuberpack redeploy --service server` re-pinne le digest du tag : le plan
résout le tag au moment du plan et l'épingle dans le fichier généré,
sans toucher au manifeste et sans builder de build. Sinon, modifiez le
tag dans le manifeste puis `deploy`. Un tag mobile (comme `release`)
repris tel quel est donc re-résolu à chaque `deploy`, même sans toucher
au manifeste.

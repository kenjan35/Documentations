Kubernetes est une plateforme open source portable et extensible pour gérer les charges de travail et les services conteneurisés, qui facilite à la fois la configuration déclarative et l'automatisation.

Kubernetes n'est pas un système PaaS (Platform as a Service) traditionnel et tout compris.
 Étant donné que Kubernetes fonctionne au niveau des conteneurs plutôt qu'au niveau du matériel, il fournit certaines fonctionnalités généralement applicables communes aux offres PaaS, telles que le déploiement, la mise à l'échelle, l'équilibrage de charge, et permet aux utilisateurs d'intégrer leurs solutions de journalisation, de surveillance et d'alerte.

Docker sert principalement à créer et exécuter des conteneurs. Kubernetes sert à gérer et orchestrer des conteneurs, souvent sur plusieurs machines.

```
Imagine que tu as :

        Kubernetes
             │
    ┌────────┼────────┐
    ↓        ↓        ↓
 Node 1    Node 2    Node 3
    │        │        │
  Pod      Pod      Pod
   │        │        │
Container Container Container
```

Kubernetes peut notamment :

* démarrer des conteneurs ;
* arrêter/remplacer automatiquement des conteneurs ;
* redémarrer une application qui plante ;
* répartir les applications entre plusieurs machines ;
* faire du scaling ;
* gérer le réseau entre les applications ;
* effectuer des mises à jour progressivement ;
* exposer les applications à travers des Services/Ingress ;
* maintenir l'état souhaité du système.

Par exemple, tu demandes :
```
Je veux 3 instances de mon application.
```
Kubernetes essaie constamment de maintenir :

```
Application
├── Pod 1
├── Pod 2
└── Pod 3
```

Si Pod 2 tombe :

```
Application
├── Pod 1
├── ❌ Pod 2
└── Pod 3
```

Kubernetes peut créer automatiquement un nouveau Pod :

```
Application
├── Pod 1
├── Pod 3
└── Pod 4
```

Un Pod est la plus petite unité déployable de Kubernetes.

Le point important à retenir :

Un Pod est une enveloppe dans laquelle Kubernetes fait tourner un ou plusieurs conteneurs.

1. Le rapport Docker → Pod

Avec Docker, tu peux avoir :

```
Docker
  │
  └── Conteneur
       └── Application
```

Avec Kubernetes :

```
Kubernetes
    │
    └── Pod
         │
         └── Conteneur
              └── Application
```

## Comprendre la communication entre Server et ServerWorker
Avant d'installer K3s, il faut comprendre comment les deux machines vont communiquer.

Notre objectif est de comprendre ce qui se passe lorsqu'un Worker rejoint un cluster Kubernetes.
### 1. Comprendre le rôle du Server
Le Server va héberger le Control Plane de Kubernetes.

Il expose notamment une API appelée Kubernetes API Server.
```
Server — 192.168.56.110
K3s Server
     |
     |
Kubernetes API Server
6443
Port TCP utilisé par les agents pour communiquer avec le serveur
     |
     |
ServerWorker — 192.168.56.111
K3s Agent
```

Le Worker devra pouvoir contacter l'API Server sur le port TCP 6443.

### 2. Comprendre les ports réseau
Voici les principaux ports à connaître pour ton projet :
```
Port	Protocole	Utilisation
6443	TCP	Kubernetes API Server
10250	TCP	Kubelet API
8472	UDP	Flannel VXLAN (si utilisé)
22	TCP	SSH
```

Attention : tous ces ports n'ont pas besoin d'être ouverts sur toutes les interfaces. Par exemple, le port 6443 doit être accessible depuis les agents vers le Server.

### 3. Tester la connectivité du port 6443
Pour le moment, K3s n'est pas encore installé. Il est donc normal que le port 6443 ne soit pas ouvert.

Depuis ServerWorker, tu peux tester :
```bash
nc -zv 192.168.56.110 6443
```

Tu obtiendras probablement une erreur de connexion refusée.

C'est normal : aucun service n'écoute encore sur ce port.

Tu peux également vérifier les interfaces réseau :
```bash
ip addr
```

Et les routes :
```bash
ip route
```

Ces deux commandes sont importantes pour comprendre comment Linux choisit une interface pour joindre une adresse IP.

### 4. Comprendre le fonctionnement du token
Une fois K3s installé sur Server, un fichier sera créé :
```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Ce fichier contient le token utilisé pour authentifier les agents qui souhaitent rejoindre le cluster.

Le Worker aura besoin de deux informations :
```
K3S_URL
K3S_TOKEN
```

Par exemple :
```
K3S_URL=https://192.168.56.110:6443
K3S_TOKEN=<token-du-server>
```

Le token est un secret : ne le publie pas et ne le place pas directement dans un dépôt Git.

## Installation de K3s Server

### 1. Se connecter au Server

Depuis l'ordinateur :

```bash
vagrant ssh atolojanS
```

### Comprendre ce que nous allons installer

K3s est une distribution legere de Kubernetes.

Lorsqu'on installe K3s en mode Server, plusieurs composants sont installes et configures automatiquement.

```md
K3s Server

    **API Server**
    Reçoit les requêtes Kubernetes.

    **Scheduler**
    Décide sur quel Worker placer les Pods.

    **Controller Manager**
    Maintient le cluster dans l'état souhaité.

    **Datastore**
    Stocke l'état du cluster (SQLite par défaut pour un Server K3s autonome).
```

Tu n'as pas besoin d'installer chacun de ces composants manuellement.

### 3. Comprendre la commande d'installation
L'installation se fait directement dans les machines virtuelles, pas sur ton ordinateur hôte.
La commande officielle d'installation de K3s ressemble à ceci :

```
curl -sfL https://get.k3s.io | sh -
```

Décomposons-la.

| Élément | Fonction |
|---|---|
| curl | Télécharge le script |
| -s | Mode silencieux |
| -f | Échoue en cas d'erreur HTTP |
| -L | Suit les redirections |
| | | Transmet le résultat à la commande suivante |
| sh - | Exécute le script avec le shell |

En résumé :

```
Internet
   |
   v
get.k3s.io
   |
   v
Script d'installation
   |
   v
Installation de K3s
```

Attention : cette commande installe K3s avec ses paramètres par défaut. Pour ton projet, nous allons préciser certaines options.

### 4. Installer K3s en mode Server
Nous voulons que ton serveur utilise cette adresse :
```
192.168.56.110
```

Nous allons également lui demander d'utiliser cette adresse comme endpoint d'enregistrement des agents.

1. Préparer les deux machines
Depuis ton ordinateur hôte, démarre les VM :
```
vagrant up
```

Connecte-toi au serveur :
```
vagrant ssh Server
```


Vérifie que tu as accès à Internet :
```
ping -c 3 google.com
```


Fais également cette vérification sur ServerWorker :
```
vagrant ssh ServerWorker
```


K3s doit pouvoir télécharger ses composants et les deux machines doivent pouvoir communiquer sur leur réseau privé.

Important : dans ton Vagrantfile, tu avais configuré 512 Mo de RAM par machine. C'est très limité pour K3s. Si ton ordinateur le permet, prévois plutôt 2 Go pour Server et 1 Go pour ServerWorker.

2. Installer K3s sur Server (mode server)

Connecte-toi à la première VM :
```
vagrant ssh Server
```


Vérifie son adresse IP :
```
ip addr
```


Tu dois retrouver 192.168.56.110 sur l'interface du réseau privé Vagrant.

Ensuite, lance l'installation avec la commande :
```bash
curl -sfL https://get.k3s.io | \
  INSTALL_K3S_EXEC="server --node-ip=192.168.56.110 --advertise-address=192.168.56.110" \
  sh -
```


Voici les options importantes :

```
server
```

Indique que K3s doit fonctionner en mode Server.

```
--node-ip
```

Définit l'adresse IP utilisée par le nœud Kubernetes.

```
--advertise-address
```

Définit l'adresse IP annoncée par le Server aux autres composants du cluster.

Pour le moment, nous n'activons pas de configuration particulière du datastore : SQLite sera utilisé par défaut.

### 5. Vérifier l'installation
Une fois l'installation terminée, vérifie le service :
```bash
sudo systemctl status k3s
```

Tu devrais voir :
```
Active: active (running)
```

Ensuite, vérifie la version :
```bash
sudo k3s --version
```

Puis vérifie les nœuds :
```bash
sudo k3s kubectl get nodes
```

Résultat attendu à ce stade :
```
NAME      STATUS   ROLES
server    Ready    control-plane,master
```

Le Worker n'apparaît pas encore. C'est normal !

*Ready* signifie que ton nœud est opérationnel et prêt à héberger des workloads.

Si le statut est NotReady, attends quelques instants et relance la commande.

### 6. Comprendre les fichiers importants
Après l'installation, K3s crée plusieurs fichiers.
Chemin	Utilité
```
/etc/rancher/k3s/k3s.yaml	Configuration d'accès au cluster (kubeconfig)
/var/lib/rancher/k3s/server/node-token	Token d'authentification des agents
/var/lib/rancher/k3s/	Données du serveur K3s
```

Le fichier qui nous intéresse particulièrement est :
```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Il contient le token qui permettra au Worker de rejoindre le cluster.

Important
 Ne partage pas ce token publiquement. Il donne des droits d'enregistrement au cluster.

### Controller

Dans K3s, le Controller Mode désigne le mode dans lequel une machine joue le rôle de serveur de contrôle du cluster Kubernetes.

Dans ton projet, ta machine Server joue précisément ce rôle.

### 1. C'est quoi un Controller ?
Un cluster Kubernetes est composé de plusieurs éléments. Le Controller fait partie du Control Plane, c'est-à-dire le plan de contrôle du cluster.

Son rôle est de gérer et coordonner les ressources du cluster.

Par exemple, tu demandes à Kubernetes :
*Je veux exécuter 3 instances de mon application.*

Le Controller surveille l'état du cluster et veille à ce que cet objectif soit atteint.

### 2. Les principaux composants du Control Plane

```
Control Plane (Server)

Gestion du cluster Kubernetes

    API Server

    Reçoit les requêtes Kubernetes.


    Scheduler

    Décide où placer les Pods.


    Controller Manager

    Surveille et corrige l'état des ressources.


    Datastore

    Stocke l'état du cluster (SQLite par défaut dans K3s autonome).



    Communication avec les nœuds Worker

    Worker (Agent)

    Exécute les applications dans les Pods.
```

### 3. Controller vs Worker dans K3s
Server (Controller)	Worker (Agent)
Gère le cluster	Exécute les applications
Fournit l'API Kubernetes	Communique avec l'API
Possède le Control Plane	Possède kubelet et le runtime de conteneurs
Distribue les tâches	Exécute les Pods

Petite précision : dans Kubernetes, le terme Controller peut aussi désigner les contrôleurs individuels (Deployment Controller, Node Controller, etc.). Ce n'est pas exactement la même chose que le rôle Server de K3s.

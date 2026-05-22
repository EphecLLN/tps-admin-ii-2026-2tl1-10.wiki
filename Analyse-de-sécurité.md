# Analyse de sécurité

**Groupe :** 2T1-10
**Composition du groupe :** DAUB Justin, EBERHART Yonas, GROLAUX Baptiste
**Date :** 22/05/26

### Déclaration d'usage de l'IA
Pour la réalisation, l'IA Gemni 3.1 Pro a été utilisée, notamment pour l'aide à la structure du document, pour des renseignement sur des termes techniques, lainsi qu'a l''aide à la réalisation du schéma. Nous détaillons sont utilisation et les prompts ayant été ici dans le wiki annexe ici : https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-10/wiki/Annexe-IA-Analyse-de-s%C3%A9curit%C3%A9

---
## 1.  Présentation de l'infrastructure sécurisée
### 1.1. Schéma réseau

<img width="1430" height="1360" alt="image" src="https://github.com/user-attachments/assets/d4818ae9-65aa-4804-ac1b-73e99874168f" />

### 1.2. Justification du schéma

Nous avons fait en sorte de concevoir une architecture qui puisse répondre aux contraintes de la haute disponibilité (HA) ainsi que de la montée en charge. En plus de cet enjeu, nous avons également dû penser à la sécurité en appliquant les règles de sécurité importante au sein d'une architecture, que nous détaillerons ci-dessous. 
- **Haute Disponibilité (Docker Swarm)** : Afin d'assurer un déploiement de services efficace, avec de bonnes performances, nous assurons ce déploiement avec Docker Swarm. Cela implique que notre infrastructure est basé sur un cluster de nœuds (avec des Managers et des Workers), et aussi d'utiliser le load balancer de swarm qui permet de s'assurer de la transmission des requêtes. Le principe de ce load balancer est qui si un nœud tombe, alors les requêtes seront redirigé vers un autre nœud fonctionnel, cela permet de garantir une meilleur disponibilité.
- **Isolation par Microservices** : On a divisé l'API monolithique, et utilisé Nginx pour qu'il agisse comme une API Gateway. Il se charge ainsi de faire le routage vers les conteneur adapté en fonction de son endpoint (ex : `/api/products/`, `/api/products`, etc.). Cette API permet ainsi de limiter la compromission d'un service sur le reste du backend, si par exemple un service tombe, l'API Gateway pourra le voir et rediriger ailleurs et interrompre le trafic vers le service en panne. 
- **Protection contre les abus** : Il a fallu également prévoir un système qui permet de se protéger contre un nombre de requête abusif. Pour cela on utilise aussi nginx qui contient une option permettant de limiter le nombre de requêtes par minute. Grâce à ça, cela permet de protéger infrastructure des attaques par déni (DDoS), et une utilisation abusive qui pourraient mener à faire planter des services de l'infrastructure.
- **Délégation et Cache (CDN & Redis)** : En plus d'assurer un déploiement efficace, il faut que les données chargent rapidement, on utilise donc un cache avec Redis. Son utilisation permet de ne pas surcharger la base de données MySQL, et de stocker de côté des données fréquemment utilisé pour permettre un chargement rapide. Quant au trafic, il faut réduire la surface d'exposition du serveur web sur internet, l'outil permettant de faire cette tâche est Gcore il se charge d'absorber le trafic statique en périphérie, pour limiter l'exposition et assurer une meilleur sécurité. 
- **Découplage Asynchrone** : Gérer de grosses requêtes en même temps risque d'impacter les performances, et la disponibilité des services. Pour cela l'infrastructure prévoit des filles d'attentes à travers un Message Broker (ici RabbitMQ). Avec ça, les calculs les plus lourds n'impacteront pas les requêtes HTTP, elles seront placés dans une file d'attente et pris en charge par le service adapté. 

### 2.1. Identification et description des flux

| Source                    | Destination               | Protocole | Port             | Sens            | Justification                                                                                         |
| :------------------------ | :------------------------ | :-------- | :--------------- | :-------------- | :---------------------------------------------------------------------------------------------------- |
| Client Web                | CDN (Gcore)               | HTTPS     | 443/tcp          | Entrant         | Accès utilisateur public pour le contenu statique qui est mis en cache                                |
| Client/CDN                | Nginx                     | HTTPS     | 443/tcp          | Entrant         | Point d'entrée sécurisé vers l'application et l'API Gateway                                           |
| Nginx                     | Microservices API (Flask) | HTTP      | 80/tcp (interne) | Entrant/Sortant | Routage interne dynamique en fonction des endpoints qui sont utilisés                                 |
| Microservices API         | Redis                     | TCP       | 6379/tcp         | Entrant/sortant | Vérification et mise à jour du cache en mémoire                                                       |
| Microservices API         | RabbitMQ                  | TCP       | 5672/tcp         | Sortant         | Envoi de messages vers la fille d'attente                                                             |
| Workers (Python)          | RabbitMQ                  | TCP       | 5672/tcp         | Entrant/Sortant | Ecoute et récupère les tâches à traiter depuis la fille d'attente, puis les envois au service adapté. |
| Microservices API/Workers | MySQL                     | TCP       | 3306/tcp         | Entrant/Sortant | Persistance des données métiers et utilisateurs                                                       |

### 2.2. Analyse  des Flux

- **Flux nécessaires** :  L'ensemble des flux indiqués ci-dessus sont importants pour le fonctionnent de l'application. Sans ces flux il manquerait un point de communication essentiel, et les services ne pourraient pas communiquer entre eux. Cela en impacterait d'autre qui ne recevrait pas les données qu'ils attendent, et altérerait leurs fonctionnements. Ici, l’exposition externe et donc publique s'effectue uniquement avec Nginx, sans lui aucun flux ne pourrait partir vers internet.
- **Moindre privilège** : Les bases de données (MySQL, Redis) et le broker (RabbitMQ) ne sont pas exposés sur des ports d'hôtes physiques. Pour qu'ils ne soient pas exposés, nous les avons mis sur le réseau *overlay* de Docker Swarm. Il s'agit d'un réseau non exposé et donc non accessible depuis l'extérieur, autrement dis ils sont hors de la DMZ. Les workers peuvent communiquer avec d'autres services mais uniquement à RabbitMQ et MySQL, en étant aussi dans le réseau *overlay* il ne peuvent pas effectuer de communication vers l'extérieur, cela garantis que les données resterons bien privé. 
- **Intégrité et confidentialité** : Du côté publique la communication est chiffré grâce à HTTPS, et côté réseau le réseau `overlay`, le chiffrement est garanti grâce au Swarm qui chiffre le trafic. Néanmoins, pour le trafic entre les conteneurs passent en clair sur le réseau virtuel il y a ici un risque par l'absence de chiffrement. Cela implique que si nœud hôte est compromis, alors les données pourrait être récupérés. 
---

## 3. Analyse de Sécurité
### 3.1. Identification des Biens

- **Actif 1 : Base de données (MySQL) :** Il stocke les données et les informations importants de WoodyToys. Il est l'actif le plus important à sécuriser et celui qui est le plus adapté à être attaqué notamment ou du vol de données pour de la revente par exemple.
- **Actif 2 : Noeuds "Managers" Docker Swarm :** Ils gèrent l'état du cluster ainsi que la planification des tâches. Si il est détourné, toute l'infrastructure peut être compromise et donner le contrôle total de infrastructure et des containers à des individus potentiellement malveillant. 
- **Actif 3 : Message Broker (RabbitMQ) & Cache (Redis) :** Ils permettent d'obtenir de bonnes performances, et d'assurer l'intégrité des processus asynchrones. La mise hors service entraînerait une baise significatif des performances, et ralentirait les services. 
- **Actif 4 : API Gateway (Nginx)** : C'est le point d'entré pour la connexion, également important à protéger car il représente celui qui donne l'accès à l'ensemble du système. Une mise hors service aurait donc un impact important pour l’entreprise, et sur la disponibilité des services. 

### 3.2. Analyse de risques

| #   | Bien                  | Vulnérabilité                                                                 | Menace                                                                                               | Probabilité | Impact    | Estimation du risque | Contre-mesure                                                                                                                                                                                                                                                                      |
| --- | --------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------- | --------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Noeuds Managers Swarm | Exposition de l'API Docker (socket) ou risque que l'accès SSH soit compromis  | Contrôle total sur le cluster et déploiement de contenus malveillants                                | Faible      | Très Fort | Elevé                | Mettre en place d'une restriction au niveau de l'accès SSH, notamment avec uniquement l'utilisation de clé pour l'authentification. Egalement séparer physiquement ou logiquement les rôles Manager/Worker, pour mieux en restreindre l'accès et garantir une meilleur protection. |
| 2   | Base de données       | Entrées non validées et vérifiés dans les microservices FLask                 | Injections de requêtes SQL                                                                           | Moyenne     | Fort      | Elevé                | Sécuriser les *inputs* dans tous les microservices, et utiliser des requêtes paramétrées, spécialement pour la base de donnée.                                                                                                                                                     |
| 3   | RabbitMQ/API          | Absence de limite de taille ou sur le nombre de messages envoyés dans la file | Saturation de la mémoire de RabbitMQ, et plantage du service                                         | Moyenne     | Moyen     | Moyen                | Implémenter des limites de taille de fille d'attente, pour éviter un abus et l'arrivé d'une charge trop importante, il faut aussi pour cela bien mettre en place un Rate Limiting sur Nginx pour limiter les requêtes.                                                             |
| 4   | Redis                 | Base de donnée pour le cache non sécurisé, sans mise authentification         | Risque d'altération des données en cache, si un personne malveillante pénètre dans le réseau interne | Faible      | Moyen     | Moyen                | Mettre en place l'authentification (avec l'option `requirepass`) dans le fichier de configuration Redis, pour éviter que le cache soit compromis.                                                                                                                                  |
| 5   | Nginx                 | Mauvaise configuration, pour la gestion du trafic massif                      | Indisponibilité d'accéder au service (DDoS)                                                          | Moyenne     | Fort      | Elevé                | Utilisation d'une délégation stricte sur CDN Gcore pour le cache, et maintenir des directives strictes `limites_req`, pour la limite des requêtes et éviter un abus.                                                                                                               |

### 3.3.  Choix des contre-mesures et risques résiduels

**Sélection des contre-mesures :**
- **Renforcement de la sécurisation de Swarm** : Vu qu'un accès malveillant aux nœuds Managers provoque un impact critique sur l'infrastructure, il est prioritaire de renforcer sa sécurisation. Il faut les configurer pour qu'aucune tâches applicative puisent tourner pour garantir la stabilité, et isoler les processus vitaux du cluster.
- **Rate Limiting** : Il est facile de faire plein de requêtes d'affilié avec de simple commandes, il convient donc de bien la mettre en place et de bien la configurer, pour permettre de laisser passer uniquement un nombre raisonnable de requêtes. Il est important pour que les services ne soient pas saturé, et garantir que les services resterons disponibles.
- **Isolation réseau** : Il faut absolument utiliser des réseaux multiples et séparer la zone exposé, pour ne pas exposer les données sensibles à la vue de tous. On utilise donc des réseaux `overlay` afin que les communications internes ne fuitent pas sur l'hôte physique.

**Risques résiduels  :**

- *Piratage d'un compteur utilisateur* : Bien que des mécanismes de protection soient utilisés, il y a toujours un risque que les accès se fassent voler notamment via du phshing. Un employé pourrait croire qu'il a reçu un mail légitime alors que non, et ces identifiants se retrouvent volé, et la personne malveillante derrière ce mail peut entrer. 
- *Vulnérabilités logicielles (Zero-day)* : Il y a toujours un certain risque qu'une faille apparaisse dans l'image d'un des conteurs, et ouvrent des vulnérabilités que les pirates pourraient utiliser pour s'introduire. 

---
## 4. Monitoring et maintenance
- **Monitoring des nœuds et services** : Leur état peuvent être surveillé avec `docker service ls` ou `docker service ps`, il est essentiel de les surveiller pour être sur qu'il ont un nombre de *replicas* suffisant par rapport à ce qui est attendu
- **Surveillance des files d'attente** :  Pour cela il faut regarder l'état de RabbitMQ pour s'assurer que les messages sont bien consommés par les workers et ne restent pas bloquer, notamment en regardant les logs de ce conteneur. 
- **Mise à jour sans interruption** : Pour une mise à jour en continu et de manière automatique il faut utiliser la commande `docker service update` afin d'appliquer les patchs de sécurité sur les images sur sans interruption de service. Il faut néanmoins vérifier les versions actuels, et penser à bien s'assurer que aucune nouvelle mise à jour sois disponible. 

---

## 5. Continuité d'Activité et Reprise (BCP / DRP)
### 5.1. Plan de Continuité d'Activité (BCP)

Grâce au déploiement de service via Swarm, la continuité du fonctionnement des services peut être facilement garanti. Il surveille en permanence l'état d'un nœud, et s'il s'avère qu'il est défectueux, alors il peut redémarrer automatiquement les tâche sur d'autres nœuds fonctionnels. Et côté serveur, pour faire faces aux pannes, un Round-Robin DNS et un CDN est utilisé pour que le trafic soit redirigé vers un serveur fonctionnel, et continuer de garantir la disponibilité. 

### 5.2. Plan de Reprise après Sinistre (DRP)

- **Objectifs :**
  - **RTO (Recovery Time Objective) : 4 heures**. Etant donné que l'ensemble de l’infrastructure est stocké sous forme de code (`docker-compose.yaml` pour le déploiement `docker stack deploy`), le déploiement d'un nouveau cluster pourra se réaliser rapidement et de manière efficace et il sera facilement  possible d'adapter les éventuels réglages. Ce long délai malgré un déploiement rapide s’explique par le temps nécessaire pour restaurer l'ensemble de la base de donnée (surtout si elle possède beaucoup de donnée), ainsi que la propagation DNS.
  - **RPO (Recovery Point Objective) : 24 heures** Les pertes sur  une journée sont acceptable, grâce à la génération de dumps SQL quotidiens, cela permet de récupérer au moins les données de la journée précédente. Ce backup ne concerne pas Redis et RabbitMQ, car ils stockent du cache et leurs données sont éphémères. 
- **Stratégie de sauvegarde :** Utilisation de dumps automatisés de la base de données MySQL, exportés de manière chiffrée hors du cluster, pour garder un backup sécurisé de la base de donnée. Il pourra être stocké sur un stockage S3 ou un VPS distinct. De plus un sauvegarde de l’ensemble de la configurations et des fichiers de config sur un repo github est réalisé. Les images personnalisés crée via les `Dockerfile` sont aussi sauvegardé pour être réutilisé plus rapidement. 
- **Procédure de reprise :** 
	1. Se munir de nouveaux VPS et mettre en service un nouveau Swarm (`docker swarm init`)
	2. Cloner le repository Git qui contient le fichier de stack ainsi que l'ensemble des configurations (`git clone <url du repo>`)
	3. Récupérer les images personnalisés sur le Docker Hub (`docker pull <nom_de_l_image:tag>)
	4. Lancer la base de données tout en s'assurant qu'elle isolé sur son réseau, et restaurer le dernier dump SQL
	5. Déployer l'ensemble des microservices avec `docker stack deploy`
	6. Mettre à jour la zone DNS pour pointer vers les nouvelles IP des noeuds Swarm. 
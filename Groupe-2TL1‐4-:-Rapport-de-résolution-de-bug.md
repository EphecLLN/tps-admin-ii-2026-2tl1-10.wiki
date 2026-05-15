# Rapport de résolution de bug 
- Nom du groupe : 2TL1-4
- Auteurs du bug report : Mustafa Hasanov, Lucas Schenkel, Arnaud Peeters 
- Lien vers l'issue Github du bug considéré : 
https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-4/issues/2

## 1. Retour sur la reproduction du bug 
Tout d'abord la récupération des fichiers c'est faite sans aucun soucis, la procédure était claire et a permis de facilement avoir les mêmes fichiers que la situation décrite.
Néanmoins, il y a eu de vrai difficultés pour reproduire le bug. En effet, des config de certains fichiers étaient prévu pour fonctionner sur le VPS du groupe signalant le bug, ce qui fait que sans modification la reproduction ne fonctionne pas. 

- Il aurait d'abord fallu faire le tri sur les fichiers vraiment nécessaire, les fichiers pour le conteneur bind étaient présents, mais cela n'était pas nécessaire le but étant de reproduire le bug sur notre propre vps. Par conséquent cela nous a d'abord laissé pensé qu'il était nécessaire des les utiliser alors que non.
- Ensuite dans le fichier `nignx.conf`, la configuration pour le conteneur php ne permettait pas de démarrer le service avec notre VPS, car l'adresse ip était codé en dur (`fastcgi_pass 172.17.0.5:9000;`). 
- L'infrastructure réseau manquait de clarté on ne connaissait pas les ports utilisés. Il a fallu par conséquent et pour régler le problème d'ip en dur écrire un `docker-compose.yml`, comme ceci :

``` YAML
version: '3.8'

services:
  web:
    build: ./web
    ports:
      - "8080:8080"
    volumes:
      - ./web/html:/var/www/html:ro
    depends_on:
      - php

  php:
    build: ./php
    volumes:
      - ./web/html:/var/www/html:ro

  db:
    image: mariadb:10.5
    environment:
      MYSQL_ROOT_PASSWORD: mypass
      MYSQL_DATABASE: woodytoys
    volumes:
      - ./php/db/woodytoys.sql:/docker-entrypoint-initdb.d/init.sql:ro
```

Cela a permit de remplacer la ligne de l'ip en dur par `fastcgi_pass php:9000;`, ce qui permet d'utiliser l'ip généré par le service php de docker et donc de le démarrer sur notre VPS.

Après l'ensemble de ces ajustements le bug a pu être reproduit à l'identique, comme cela était décrit dans le bug report, le bug a donc pu facilement être constaté, malgré l’infrastructure non adapté. 

## 2. Analyse du problème

## Symptôme 1 : Fuite du code source PHP 
Au lieu de voir du code entièrement HTML, le code source PHP apparaît entièrement dans le code source de la page. En réalité on devrait observer du code HTML avec le tableau de donnée traité par PHP.
- **Commande** : Depuis la machine hôte, on a effectué une requête HTTP basique avec `curl -s http://localhost:8000` (ou bien alors depuis un navigateur inspecter le code source)
- **Résultat obtenu** : La page qui est retourné par le serveur n'est pas une page généré, mais tout simplement **le code source du fichier PHP**, cela fait donc apparaître les informations de connexion à la base de données ainsi que les identifiants en clair (voir Screenshot ci dessous)

<img width="2778" height="1383" alt="image" src="https://github.com/user-attachments/assets/39e5c549-8945-40d9-9491-bd4f441ba088" />

- **Conclusions :**
	- Le serveur web Nginx est bien accessible, car on obtient un code 200, et la page est affiché sans erreurs dans la console
	- Nginx ne s'occupe pas de traiter le php, la requête php n'est pas transmise au conteneur FastCGI, il traite le fichier comme si il s'agissait d'un document texte statique. 

## Symptôme 2 : Configuration de la base de données "harcodée"

Dans la configuration de la base de donnée l'adresse IP indiqué est en brute, et n'est pas apate à s'adapter à d'autres machines. 
- **Commande** : Consultation du code source via inspecter dans le navigateur, ou du fichier index.html
- **Résultat obtenu :** La variable de connexion à la base de données est définie par : `$dbhost = '172.17.0.5';`. (Voir Screenshot ci dessus). Une connection directe à la base de donnée entraine un connection timeout car l'ip n'existe pas dans notre environnent (Voir screenshoot ci dessous)

<img width="2772" height="229" alt="image" src="https://github.com/user-attachments/assets/ab93cb1f-c06b-4e85-adbb-970dd9198d52" />

- **Conclusions :**
	- L'adresse IP de la base de donnée a été écrite en brute. Mais dans le cadre de l'utilisation de Docker,  les adresses IP ne sont pas fixes, elles changent d'une machine à une autre.
	- Ce problème d'adresse fait donc planter la base de données, et étant donnée qu'aucun conteneur de BDD n'existe il faut le créer pour qu'il obtienne une adresse dynamique grâce à docker (*voir fichier docker-compose.yml de la partie 1*) 

## 3. Explication du problème 

-  **Le bug principal (la non exécution du code PHP) :** L'origine de ce problème provient du fichier `nginx.conf`, il y a un problème dans le bloc nginx par rapport au nom du fichier utilisé. Le bloc index n'utilise pas de fichier php `index index.html index.htm;`. De plus le fichier qui est censé gérer le php est nomée `index.html` alors qu'il devrait être nommée `index.php`, et le bloc nginx suivant `location ~* \.php` indique qu'il s'attend à recevoir un fichier en `.php`, et vu que ce n'est pas le cas il ne fait rien et ignore le fichier pour le laisser tel quel.
- **Erreur de connexion à la BDD :** La présence de l'IP fixe (`172.17.0.5`) au lieu du nom d'hôte  DNS docker (ex : `db`) empêche la portabilité de l’infrastructure. Le code tente donc de se connecter à une adresse qui n'a ici aucun service de BDD, et par conséquent la connexion échoue. 

# 4. Correction du bug

1. **Correction du fichier Nginx** : Dans le fichier `web/config/nginx.conf`, mettre `index.php` à la directive `index` et s'assurer que le fichier utilisé possède une extension `.php` (ex : `index.php`)

``` nginx
location / { 
	root /var/www/html/www; 
	index index.php index.html index.htm; # Ajout de index.php 
}
```

2. **Correction de la connexion à la BDD** : Editer le fichier `index.php` pour pouvoir utiliser un nom d'hôte relatif à l’environnement Docker, et non une IP fixe. 
		--> Il faut remplacer `$dbhost = '172.17.0.5';` par `$dbhost = 'db';` (*dans le cas où on ajouterait un conteneur nommée 'db' à l'infrastrucutre*)

3. **Correction de l’infrastructure**  : Il faut ajouter un service de base de donnée dans le `docker-compose.yml` et y injecter les données de la DB "WoodyToys" pour que le script PHP puisse lire les données. 

# 5. Validation

## Procédure
Une fois l'ensemble de ces corrections effectués, on doit pouvoir observer le code entirèement html, avec un tableau traité par php. 
- On peut l'observer à travers la commande `curl -s http://localhost:8000` ou en faisant inspecter dans le navigateur
- Sur la page on doit pouvoir observer les données présentes dans la base de donnée, cela prouve que la connexion fonctionne et que les données sont bien lues. 

## Vérification
Sur la page web on observe bien un tableau, avec les données de la base de données qui sont présentes. Si on observe le code source sur la page, on observe bien que le php a disparu, et que seul le html est présent. On observe la présence de balises `<tr>` et `<th>` du tableau, qui ont maintenant bien été généré par php (*voir screenshoot ci dessous*). 
<img width="2828" height="1278" alt="image" src="https://github.com/user-attachments/assets/c8cc7711-8f72-42c0-9f5f-e0f977d74824" />

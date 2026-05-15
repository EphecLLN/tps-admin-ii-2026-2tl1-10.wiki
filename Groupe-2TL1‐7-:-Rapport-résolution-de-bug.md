# Rapport de résolution de bug 

- Nom du groupe : 2TL1-7
- Auteurs du bug report : MEURIE Gaulthier, PINTO Daniel, TALA TAWEMBE William
- Lien vers l'issue Github du bug considéré : 
https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-7/wiki/Bug-Report

## 1. Retour sur la reproduction du bug

La reproduction total n'a pas été possible, en raison de l'absence totale des fichiers utilisés dans les cadre du bug. De plus, le bug report du groupe fait uniquement preuve de la description d'un bug, et n'indique sous aucun prétexte comment le reproduire. Seul une description de l'infrastructure et des conteneurs utilisés on permis de reproduire partiellement l’environnement dans lequel le bug ce produit. 
En l'absence de fichier et de détails sur quels fichiers récupérer, nous avons du fouiller le repo du groupe, pour trouver d'éventuel traces de fichiers permettant de refaire l'infrastructure avec leur réglages. Nous avons pu seulement reprendre les fichiers de leur TP5, et adapter le docker-compose.yml  a notre vps, ce qui a permis de reproduire un environnement similaire à celui qui était décrit. 
Malgré l'absence de fichier et de protocole de lancement,  c'est grâce à la description de l'environnement que le bug a pu finalement être reproduit malgré quelques différences. 

## 2. Analyse du problème

## Symptôme unique : Défaillance de l'upstream (Erreur 502/504)
C'est grâce à la capture des logs nginx, que malgré l'absence des fichiers utilisées, nous avons pu identifier le problème de leur infrastrucutre. Et avec les fichiers que nous avons récupéré de leur TP5 nous avons pu finalement constater le même problème qui était décrit.
- **Outil utilisé :** Analyse des logs nginx de l'équipe avec la photo et la commande `docker compose logs web` et connexion à la page sur le navigateur
- **Résultat obtenu :** Le serveur renvoie une erreur HTTP. Ici nous avons obtenus `504` au lieu du `502`, car dans leur contexte `502` l'interface contacté n'a pas été trouvé, et chez nous avons créer un réseau `tp7_default` qui connait l'interface ce qui fait qu'il essaye de rejoindre l'adresse mais vu qu'elle existe pas au bout d'une minute il y a un `504`. Malgré la différence de code l'erreur revient bien au même l'adresse n'est pas joignable. Et nous observons le problème d'adresse dans les logs à cette ligne `upstream timed out (110: Connection timed out) while connecting to upstream [...] upstream: "fastcgi://172.18.0.3:9000"`

<img width="2734" height="316" alt="image" src="https://github.com/user-attachments/assets/1b7e5524-3ec1-45e4-9b4e-516f0ee351b0" />
<img width="2744" height="394" alt="image" src="https://github.com/user-attachments/assets/889d0ec4-2037-48e5-a3ea-cd3f9bca5499" />

- **Conclusions :** Nginx fonctionne et écoute les requêtes clientes
	- Mais le lien ente le serveur web (Nginx) et le moteur d'exécution (PHP-FPM) est rompu.
	- Le serveur web cherche à joindre une adresse IP statique `172.18.0.3`

## 3. Explication du problème 

**Le bug en lui-même** : Dans le fichier de configuration nginx (`nginx.conf`), la directive de transfert vers le PHP a été codée en dur avec une adresse IP interne temporaire : `fastcgi_pass 172.18.0.3:9000;` 
**Explication :**
Avec une infrastructure Docker, les adresses IP des conteneurs et les plages de sous-réseaux changent. Docker se charge d'attribuer les plages IP aux réseaux dans l'ordre dans lequel ils ont été démarrés. 
1. Lorsque l'équipe à travaillé sur le TP5, de leur côté le réseau WEB avait une adresse IP sur la plage `172.18.x.x`, ce qui explique que cette IP en dur fonctionnait pendant ce temps là
2. Mais lors de l'ajout du serveur mail au TP7, un nouveau réseau à dû être crée. Et lors du redémarrage de docker le nouveau réseau pour le mail a démarré avant celui du web c'est donc par conséquent lui qui a repris la plage `172.18.x.x`, tandis que le web en reçoit une autre.
3. Vu que l'IP est codé en dur le fichier nginx les requêtes HTTP continuent donc d'arriver vers l'ancienne adresse, qui pointe donc maintenant vers le mail, c'est ceci qui provoque une erreur de routage ou un timeout de connexion. 

# 4. Correction du bug

Afin de corriger cela, et faire en sorte que infrastructure s'adapte au changements de réseaux docker, il faut utiliser directement le résolveur DNS de docker.  
1. Editer le fichier `nginx.conf` situé dans le dossier de configuration web
2. Trouver la ligne `fastcgi_pass 172.18.0.3:9000`
3. Remplacer cette IP statique par le nom du service PHP utilisé dans le `docker-compose.yml` (par ex : `php`) : `fastcgi_pass php:9000;`

# 5. Validation

## Procédure 
- **Commande 1** : Redémarrer l’infrastructure web pour appliquer la nouvelle configuration avec `docker compose restart web` 
	- **Résultat attendu** : Nginx redémarrer sans erreur de syntaxe (*A condition de créer un ficher .php qui n'était pas présent on a d'abord eu 404 mais après la création il n'y a plus d'erreur*)
- **Commande 2** : Lancer une requête HTTP depuis l'hôte avec `curl -I http://localhost:80`
	- **Résultat attendu** : Le serveur renvoie un code `HTTP/1.1 200 OK`, ce qui confirme que la résolution DNS de `php` fonctionne et que le trafic est correctement routé, quel que soit le sous-réseau attribué. 
## Vérification 
- L'application de la procédure renvoie bien un `200` via le curl, et la page web est visible avec le contenu du fichier PHP
<img width="2734" height="451" alt="image" src="https://github.com/user-attachments/assets/81982ee3-2758-47ee-a878-e671963c334f" />
<img width="2068" height="393" alt="image" src="https://github.com/user-attachments/assets/620a60d4-6ac8-4700-b29e-e31cac6603a6" />
- Le problème de conflit IP/erreur d'uprstream est résolu de manière permanente. 
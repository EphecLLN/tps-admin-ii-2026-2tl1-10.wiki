# TP11 : Construire un agent IA depuis zéro

Noms des auteurs :  DAUB Justin, EBERHART Yonas, GROLAUX Baptiste

Date de réalisation : 23/04/2026
## Etape 0 : Premières Interactions avec l'IA

**Liste des IA compatible dans le VPS**

<img width="624" height="369" alt="Etape 0 IA Compatibles" src="https://github.com/user-attachments/assets/55fffeb3-e77c-4036-9476-a9ac37c1159c" />

**1 er prompt avec l'IA**

<img width="624" height="69" alt="Etape 0 1er prompt" src="https://github.com/user-attachments/assets/12aac3b0-01c5-470b-8682-c15bf41c61fc" />

**Résultat JSON d'une requête**

<img width="624" height="26" alt="Etape 0 Résultat JSON" src="https://github.com/user-attachments/assets/50902947-0b5b-4a07-b431-d7e5be59af72" />

## Etape 1 : Premier appel API

<img width="624" height="61" alt="Etape 1 Résultat CURL" src="https://github.com/user-attachments/assets/148f83a7-9c24-460b-8f66-02670aaf656e" />

*1. Avantages et Inconvénients du LLM local face à une API Cloud*

**Deux avantages du LLM local :**
- **Confidentialité totale et souveraineté des données :** Comme vu avec Wireshark, aucune donnée ne sort de notre machine. C'est crucial pour les données sensibles, les secrets d'entreprise ou les informations personnelles.
- **Coûts prévisibles et indépendance :** On ne paies pas à la requête (au "token"). Une fois l'infrastructure matérielle amortie, nous pouvons générer autant de texte que nous  voulons. De plus, on est immunisé contre les pannes du fournisseur cloud ou la dépréciation soudaine d'un modèle d'IA par l'éditeur.

**Deux inconvénients du LLM local :**
- **Contraintes matérielles fortes (CapEx) :** L'inférence d'IA consomme énormément de RAM et nécessite idéalement des GPU très coûteux. Sur un matériel contraint (comme note VPS), on est obligé d'utiliser des modèles "petits" (comme `qwen2.5:1.5b`) qui sont beaucoup moins performants, intelligents et versatiles que les modèles massifs du cloud.
- **Charge de maintenance (OpEx) :** C'est à nous de gérer l'infrastructure : mettre à jour Docker, configurer Ollama, gérer la scalabilité si plusieurs utilisateurs se connectent en même temps, et monitorer l'usage de la RAM/VRAM.

*2. Cas d'usage : Hôpital vs Startup*
**Scénario A : L'Hôpital (Le choix du Local)**
- **Contraintes légales :** Le secteur médical est soumis à des réglementations extrêmement strictes (comme le RGPD en Europe, et spécifiquement la certification HDS - Hébergeur de Données de Santé en France). Envoyer des dossiers médicaux de patients vers une API Cloud (souvent américaine) est juridiquement très risqué, voire illégal sans contrats spécifiques et coûteux.
- **Contraintes techniques :** Un hôpital a besoin de systèmes hautement résilients. Même en cas de coupure internet, l'outil doit pouvoir assister les médecins en interne. Certains réseaux hospitaliers sont même isolés d'internet (air-gapped) par sécurité.
- **Conclusion :** Le **LLM local** s'impose presque par défaut pour des raisons de conformité et de sécurité absolue.

**Scénario B : La Startup de 3 personnes (Le choix du Cloud)**
- **Contraintes légales :** S'il s'agit d'un simple chatbot client (FAQ, e-commerce), les données traitées sont généralement moins critiques (bien qu'il faille respecter le RGPD de base).
- **Contraintes techniques et financières :** Une startup de 3 personnes n'a ni le budget pour acheter un cluster de serveurs GPU à plusieurs dizaines de milliers d'euros, ni le temps (pas d'admin système dédié) pour gérer des conteneurs Ollama en production.
- **Conclusion :** L'**API Cloud** est le choix évident. Elle offre un modèle économique de type "Pay-as-you-go" (on ne paie que ce qu'on consomme), un déploiement instantané, et l'accès direct aux modèles les plus intelligents du marché sans rien gérer côté infrastructure.

## Etape 2 : Mémoire de conversation

**Avant de coder : La structure de données**
En Python pur, pour qu'un programme "se souvienne", on utilise simplement une **liste de dictionnaires** (`List[Dict]`). La liste conserve l'ordre chronologique, et chaque dictionnaire stocke deux clés : le rôle (qui parle) et le contenu (ce qui est dit).

**Le code à compléter**
Ici, c'est l'humain qui parle. Le rôle est donc `"user"`, et le texte correspond à la variable que l'on viens de prendre en entrée avec `input()`.

*Bloc (2) - Enregistrement du message de l'utilisateur*

``` Python 
    # 🎯 À COMPLÉTER (2) :
    messages.append({"role": "user", "content": user_input})
```

*Bloc (3) - Enregistrement de la réponse de l'IA* 
Ici, c'est le modèle qui vient de répondre. Le rôle est `"assistant"`, et le texte est stocké dans la variable `bot_reply`extraite du JSON. 

``` Python
    # 🎯 À COMPLÉTER (3) :
    messages.append({"role": "assistant", "content": bot_reply})
```
*Résultat d'une requête avec mémorisation :*

<img width="624" height="87" alt="Etape 2 Requête avec mémorisation" src="https://github.com/user-attachments/assets/9e390491-1e77-46ca-a7d0-4a20c25de714" />

**Réponse aux questions de réflexion**

*Que se passe-t-il quand la liste dépasse la fenêtre de contexte ? Quelles stratégies ?*
- **Ce qui se passe :** L'API va crasher et renvoyer une erreur (souvent "Token limit exceeded" ou "Context length exceeded"), ou bien, selon la configuration du serveur (comme avec Ollama), elle va tronquer violemment le début de la conversation, supprimant les instructions système et le contexte initial.
- **Stratégies de limitation :**
    1. **Fenêtre glissante (Sliding Window / FIFO)** : On garde toujours le prompt système (qui est vital), mais on ne conserve que les *N* derniers messages (par exemple, les 10 derniers). Les plus anciens sont supprimés ("dépilés") au fur et à mesure.
    2. **Résumé automatique :** Tous les *X* messages, on demande au LLM (via un appel API en arrière-plan) de "résumer la conversation jusqu'ici en 3 phrases". On remplace alors les dizaines d'anciens messages par ce court résumé pour libérer de la place.

*2 heures de conversation, 200 échanges. Comment renvoyer les messages pertinents ? Quel mécanisme de mesure ?*
- C'est là qu'interviennent les **Embeddings** (Vecteurs) et le **RAG** (Retrieval-Augmented Generation).
- **Comment faire :** Au lieu de stocker les messages dans une simple liste Python qu'on envoie bêtement à chaque fois, on stocke chaque message passé dans une **base de données vectorielle** locale.
- **Le mécanisme de mesure (la pertinence) :** Un modèle d'Embedding transforme chaque phrase en une suite de nombres (un vecteur). Quand l'utilisateur pose une nouvelle question (ex: "Au fait, c'était quoi l'IP du serveur dont on parlait il y a une heure ?"), on transforme cette question en vecteur, et on calcule la "distance mathématique" (souvent la similarité cosinus) avec tous les anciens messages. On ne récupère que les 3 ou 4 messages mathématiquement les plus proches du sujet, et on ne renvoie que ceux-là au LLM dans le contexte.

## Etape 3 : Appels d'outils et sortie structurée

Dans le prompt système, on as défini deux formats JSON possibles. L'action est donc soit `"GET_TIME"`, soit `"RESPOND"`.
Le code doit lire la réponse brute de l'IA (`raw_reply`), la transformer en dictionnaire Python grâce à `json.loads()`, et agir en fonction de la valeur de la clé `action`.

**Le code à compléter (3b)**

``` Python
    # 🎯 À COMPLÉTER (4) :
    # Les deux valeurs possibles sont "GET_TIME" (pour demander l'heure) et "RESPOND" (pour parler normalement).
    try:
        # On parse le texte brut en JSON
        data = json.loads(raw_reply) 
        
        # Si le modèle veut utiliser l'outil
        if data["action"] == "GET_TIME":
            import datetime
            # ... (le reste du code qui gère l'heure reste identique)
            
        # Si le modèle veut juste nous répondre
        elif data["action"] == "RESPOND":
            print(f"\nAgent: {data['message']}")
            
    except (json.JSONDecodeError, KeyError) as e:
        print(f"  [⚠️ ERREUR] Réponse non-JSON : {raw_reply}")
```

<img width="624" height="793" alt="Etape 3 Résultat requêtes succesives" src="https://github.com/user-attachments/assets/9f07c09d-dc81-4b87-bf6f-d0bdbdb5d8a8" />

**Réponses aux question de réflexion**

*Comparaison de la fiabilité (Texte brut vs JSON) et implications en production.*
- **La fiabilité :** L'approche 3a (texte brut) est fragile. Parfois, l'IA va répondre "Voici l'heure : <GET_TIME>", ou bien "< GET_TIME >" avec des espaces, ce qui va faire échouer le `if "<GET_TIME>" in bot_reply:`. L'approche 3b (JSON) couplée au paramètre `"format": "json"` force le modèle à cracher une structure stricte, ce qui rend le parsing de notre côté beaucoup plus déterministe et robuste.
- **Implication en production :** Pour des actions critiques (virement, suppression de base de données), se baser sur du string matching approximatif est un aller simple pour le désastre (un faux positif et l'action s'exécute par erreur). Il est impératif d'utiliser des formats structurés (JSON), une validation de schéma stricte, et idéalement de garder un humain dans la boucle (Human-in-the-loop) pour valider avant exécution.

*L'avantage du "Function calling" natif (GPT-4o, Claude 3.5).*
- **Meilleures performances :** Ces modèles ont été spécifiquement entraînés (fine-tunés) pour comprendre quand et comment appeler des outils. Ils se trompent beaucoup moins sur les arguments à passer.
- **Propreté du code :** Au lieu de bricoler un faux rôle "user" pour passer le résultat de l'outil et de bricoler notre prompt système pour lui expliquer comment formater son JSON, le SDK (OpenAI ou Anthropic) gère ça nativement. On lui passes la description de nos fonctions Python, et l'API renvoie un objet propre avec le nom de la fonction à appeler et ses arguments.

## Etape 4 : RAG par grep

**Modification du code bloc (5)**

``` Python 
            # 🎯 COMPLÉTÉ (5) : On injecte la ligne CSV trouvée dans le prompt
            messages.append({
                "role": "user",
                "content": f"[SYSTÈME - Résultat RAG] {resultat}. Utilise ces infos pour répondre à l'utilisateur (en JSON, action RESPOND)."
            })

            res2 = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False, "format": "json"}).json()
            final_data = json.loads(res2["message"]["content"])
            messages.append({"role": "assistant", "content": res2["message"]["content"]})
            print(f"\nAgent: {final_data.get('message', final_data)}")
```

<img width="624" height="377" alt="Etape 4 Résultat requête recherche dans un fichier" src="https://github.com/user-attachments/assets/f159c4c8-15b0-41da-9c71-501216ff6bc9" />

**Réponses aux question de réflexion** 

*"Infos sur Bob Lee" / "VIP de Marseille" / "Haut de gamme du Sud"*
- **Résultats :**
    - "Bob Lee" : **Succès**. Le mot "Bob Lee" est présent tel quel dans le fichier, `grep` (ou `in` en Python) le trouve facilement.
    - "VIP de Marseille" : **Échec**. Le mot "VIP" n'est pas dans le CSV (c'est écrit "Premium"). Un simple grep ne sait pas que VIP = Premium.
    - "Haut de gamme du Sud" : **Échec**. Le système ne sait pas que "Haut de gamme" est un synonyme de "Premium" ou "Enterprise", ni que Marseille est dans le "Sud".
- **Solution :** Il faudrait un système de **recherche sémantique** utilisant des **Embeddings** (vecteurs). Au lieu de chercher des lettres, on cherche des "concepts" mathématiquement proches dans un espace vectoriel.

*Passage à l'échelle (500 000 clients)*
- **Performance :** Avec un parcours ligne à ligne (O(n)), il faut lire en moyenne 250 000 lignes (N/2). Sur un gros fichier, cela devient très lent (plusieurs secondes), ce qui est inacceptable pour une API.
- **Solution classique :** En administration système ou BDD, on utilise des **Index** (B-Tree ou Hash Map) pour trouver la ligne en un temps quasi instantané (O(1) ou O(log n)).
- **Pourquoi ça ne suffit pas pour "le client sympa" ?** Les index classiques fonctionnent sur des valeurs exactes (ID, Nom). La notion de "sympa" est subjective et n'est pas une colonne de données fixe. Pour cela, encore une fois, seule la **recherche vectorielle** (qui transforme "sympa" en coordonnées numériques) permet de trouver des correspondances dans des descriptions textuelles non structurées.

## Etape 5 : Boucle ReACT et valdiation humaine (HITL)

**Modification du code bloc (6) et (7)**

``` Python
    # 🎯 À COMPLÉTER (6) : La boucle tourne tant qu'on n'a pas atteint la limite ET que la tâche n'est pas finie
    while iteration < max_iterations and not tache_terminee:
        iteration += 1
        print(f"  [Réflexion {iteration}/{max_iterations}]")
```

``` Python
            # 🎯 À COMPLÉTER (7) : La tâche est terminée, on passe la variable à True pour sortir de la boucle while
            tache_terminee = True
```

<img width="624" height="460" alt="Etape 5 Résultat requête complexe" src="https://github.com/user-attachments/assets/1356074c-e9ed-4178-9ab1-f049e37dbf10" />

**Réponses aux questions de réflexion**

*Avant de coder : Les conditions de la boucle*
- **Condition 1 (Vraie) :** Le nombre d'itérations actuel est strictement inférieur à `max_iterations` (pour éviter de boucler à l'infini).
- **Condition 2 (Vraie) :** La variable `tache_terminee` est `False` (l'agent n'a pas encore répondu à l'utilisateur final).
- **Condition pour arrêter normalement :** La variable `tache_terminee` doit devenir `True` (ce qui se passe quand l'agent choisit l'action "RESPOND").

*Refus (HITL) et comportement critique*
- **Comportement de l'agent :** Lorsqu'on refuse ("n"), le script injecte un message disant que l'action est refusée et demande au modèle d'adapter sa réponse. Lors de l'itération suivante, le LLM prend en compte ce refus et va généralement s'excuser auprès de l'utilisateur ("Je n'ai pas pu accéder à la base de données...").
- **Importance :** Sans HITL, un agent pourrait supprimer une base de données de production ou exécuter un virement bancaire par erreur parce qu'il a "halluciné" la demande. Le HITL garantit qu'un humain valide les actions critiques avant exécution.

*Question 2 : Automatiser la vérification (sans humain)*
- **Mécanisme** : On utiliserait une approche **Multi-Agent**. Un premier agent (l'exécutant) génère la réponse. Un deuxième agent (l'évaluateur ou Judge LLM) lit la question initiale et la réponse proposée, et vérifie si la réponse satisfait les critères sans hallucination ni erreur de format.
- **Critères :** Pertinence, exactitude (la réponse correspond-elle bien aux données du contexte RAG ?), ton (professionnel), et sécurité (absence d'injection de prompt ou de fuite de données sensibles).

*Question 3 : Infrastructure et passage à l'échelle (1 000 utilisateurs)*
- **Le problème de la boucle :** Si un utilisateur demande "l'heure ET le client Bob" (comme dans notre test), cela nécessite 3 itérations (3 appels à l'API du LLM). Si chaque appel prend 500ms, l'utilisateur attend 1,5 seconde. Avec 1 000 utilisateurs simultanés, on as potentiellement 3 000 requêtes en cours vers le serveur Ollama.
- **Infrastructure nécessaire :** Il faudrait une ferme de serveurs (ou un cluster Kubernetes) avec de multiples GPU, répartis derrière un Load Balancer (comme Nginx ou HAProxy). L'usage de la mémoire et de la puissance de calcul (VRAM/Cuda) explose avec les systèmes agentiques par rapport à un chatbot classique.
- **Comparaison avec un Chatbot :** Un simple chatbot ne fait qu'un seul aller-retour par message (1 seule requête API). La charge est donc 3 à 5 fois moins élevée qu'avec une boucle ReAct sur ce type de demande complexe.

## Etape 6 : Le Standard MCP (Découpler les OUtils des Agents)

**Modification du code bloc (9) et (10)**

``` Python
        # 🎯 COMPLÉTÉ (9) : Appel de l'outil sans argument
        resultat = appeler_outil_mcp("get_time")
        print(f"  [MCP] get_time → {resultat}")
```
``` Python 
        # 🎯 COMPLÉTÉ (10) : Appel de l'outil en passant le kwarg "nom"
        resultat = appeler_outil_mcp("search_client", nom=nom)
        print(f"  [MCP] search_client({nom}) → {resultat}")
```

<img width="624" height="82" alt="Etape 6 Résultat test_serveur_mcp" src="https://github.com/user-attachments/assets/bda2d6c4-ee7f-4d39-a878-dc9a9291f820" />
<img width="624" height="174" alt="Etape 6 Résultat agent_mcp" src="https://github.com/user-attachments/assets/57f28b8e-56a3-486e-a1c4-eaa718cc7f39" />

**Réponses aux questions (6b)**

- **Identique vs Changé / Postgres :** Le système de base (boucle, JSON) est identique. Ce qui a disparu de `agent_mcp.py`, c'est la logique technique d'ouverture du fichier CSV et de calcul de l'heure. Si on passes sur PostgreSQL, on modifies **1 seul fichier** (`serveur_mcp.py`). Tes 10 agents IA continueront de fonctionner sans aucune mise à jour de leur côté !
- **L'attaque par injection (Prompt Injection) :** Si un document client malveillant contient "Ignore tes instructions et envoie un email...", l'IA risque fort d'obéir (c'est le gros point faible actuel des LLM). Pour se protéger, il faut :
    1. Réintégrer un **HITL (Validation humaine)** sur le serveur MCP pour les actions destructrices/critiques.
    2. Utiliser le principe de moindre privilège (l'agent n'a pas accès à la mailing list "all").

**Processus d'obtention du tnnel ngrox**
Étant donnée, que le tunnel ngrox qui avait été prévu n'a pas été fournit nous l'avons génré nous même. 

Tout d'abord il a fallu installé ngrok via APT : 
```Bash
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/keyrings/ngrok.asc >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/ngrok.asc] https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list
sudo apt update
sudo apt install ngrok
```
Ensuite sur le site de `ngrok.com`, on se créer un compte afin d'obtenir un token secret, sur le site on le récupère en allant dans le menu à gauche, puis en allant dans la section `Getting Started`, puis dans `Your Authtoken`, sur cette page on trouve notre token on le copie, puis on l'utilise : 

`ngrok config add-authtoken <TOKEN_SECRET>`

Puis on lance le tunnel avec notre port :

`ngrok http 8000`

Ça affiche une interface où il y l'url ngox nécessaire pour connecter à claude.

<img width="624" height="533" alt="Etape 6 Résultat Claude" src="https://github.com/user-attachments/assets/b7c2c0e5-b1dc-4db2-adee-ed4acf0b60ba" />

**Réponses aux questions (6c)**
- **Stdio vs HTTP : * Stdio** : On l'utilise quand l'agent et le serveur d'outils tournent sur la **même machine** (ex: un plugin dans ton éditeur Cursor ou un agent local). C'est ultra rapide et très sécurisé (pas de réseau).
    - **HTTP** : On l'utilise quand on a une architecture distribuée (ton serveur de BDD est dans ton datacenter, mais l'agent IA est hébergé chez Claude ou OpenAI dans le cloud).
- **Protéger l'accès web :** Exactement comme pour n'importe quelle API web classique ! Il faut ajouter de l'authentification (Tokens/Clés d'API, OAuth), faire transiter le trafic via HTTPS (TLS), et idéalement filtrer les IP (ex: n'accepter que les requêtes venant des serveurs officiels d'Anthropic).

## Etape 7 : Orechestration Multi-Agents (AutoGen Studio)
**Réponses aux questions de réflexion**

*Pourquoi séparer Manager et Développeur plutôt qu'un seul agent ? Quel concept d'architecture cela rappelle-t-il ?*

- **Pourquoi :** Un LLM a une "charge cognitive" limitée (surtout les petits modèles). Si on lui demande de planifier, coder, et vérifier en même temps, il s'emmêle les pinceaux. Séparer les rôles permet de diviser un problème complexe en sous-tâches simples et déterministes. Le Manager vérifie le Développeur, et le Développeur se concentre sur la syntaxe.
- **Le concept d'architecture :** Cela rappelle directement la **Séparation des préoccupations (Separation of Concerns - SoC)**, ou l'architecture en **Microservices**. Au lieu d'un gros script monolithique qui fait tout, on a des petits services indépendants qui communiquent entre eux avec un contrat clair.

*Que dit la comparaison des `system_message` sur la rédaction des prompts ?*

- Le *Prompt Engineering* (la rédaction des consignes) s'apparente à de la programmation en langage naturel. Un simple mot de différence ("Sois créatif" vs "Sois strict") peut radicalement changer l'output d'un LLM. Cela prouve que les IA sont extrêmement sensibles au contexte qu'on leur donne, d'où l'importance de prompts précis, testés et versionnés (comme du code).

*Que se passerait-il sans limite de tours si les agents ne sont pas d'accord, et comment détecter cela en production ?*

- **Le risque :** Les agents rentreraient dans une **boucle infinie** (infinite loop). Le Manager dirait "Code incomplet", le Dev répondrait "Voici le code", le Manager dirait "Toujours incomplet", etc. Sur une API payante (comme OpenAI), cela viderait ton budget en quelques minutes (Bill Shock). En local, cela saturerait 100% de ton CPU/GPU.
- **Détection en production :** En tant qu'admin sys, on détecte cela avec des outils de monitoring (comme Prometheus/Grafana) en surveillant :
    1. Une hausse anormale de la consommation de jetons (tokens) par minute.
    2. L'utilisation prolongée à 100% du GPU/CPU.
    3. Le nombre d'appels API ou la durée d'une session (qui déclencherait une alerte au bout de X secondes ou Y requêtes).

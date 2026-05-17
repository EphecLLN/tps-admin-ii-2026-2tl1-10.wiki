# Declaration de utilisation IA pour le Bug report et la résolution de bug

Cette annexe pour le DM du Bug report et la résolution de bug, détaille le contexte dans lequel l'intelligence artificelle a été utilisé.
La **conservation complète** contenant les prompt ayant été utilisé avec l'IA se trouve **ici** :  https://gemini.google.com/share/b5af7298b893

Elle a été utilisé comme un assitant interactive, qui nous a aidé à ce donner des idées sur comment produire notre bug, et mieux le comprendre. Cela a été la même chose pour débuger les bugs, on a décrit rapdiement le contexte, et on lui a demandé de pistes sur ce qu'il faudrait faire pour résoudre le bug et comprendre ce qui ne va pas.

## Utilisation pour la création du Bug report
- **Mise en place de l'environnemnt** : Aide pour la rédactions des fichiers d'infrastructure de test (`docker-compose.yml` et `nginx.conf`) afin de pouvoir isoler le bug du Load Balancer
- **Structuration** : Aide à la mise en forme mardown avec le template fournit (le texte n'a pas été généré, il est écrit de notre main)

## Utilisation pour la résolution des bugs
- **Aide pour le diagnostic du 1er bug** : Pour comprendre la cause de la fuite du code source, due à un défaut de configuration Nginx 
- **Aide pour le diagnostic du 2ème bug** : Pour aider à anlyser les logs fournit par l'équipe et valider nos hypothèses sur le conflits de sous-réseaux dynamiques Docker
- **Explication de terme technique** : Mise en lumière de certains éléments techniques pour pouvoir mieux comprendre et expliquer la cause du bug.

## Ce qui a été fait en autonomie (Sans IA)
- Exécution et tests des commandes sur machines virtuelles (VPS)
- Récolte des logs et captures d'écran des symptômes
- Modification et validation des corrections directement dans les envrionnements conteneurisés.
- Décision de l'architecture de résolution
- Rédaction du bug report, et des 2 rapports de résolutions de bug.
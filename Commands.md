# # ## ### # # # 📖 Référence des Commandes

## Gestion de Session

| Commande | Description |
|----------|-------------|
| `bit login` | Initialise la connexion OAuth avec Bitbucket. |
| `bit logout` | Supprime les tokens locaux. |
| `bit whoami` | Affiche l'utilisateur actuellement connecté. |
| `bit config` | Affiche ou modifie la configuration locale. |

## Opérations sur les Fichiers

| Commande | Description | Alias Git approx. |
|----------|-------------|-------------------|
| `bit add <path>` | Ajoute des fichiers à l'index. | `git add` |
| `bit commit -m "msg"` | Enregistre les modifications. | `git commit` |
| `bit status` | Affiche l'état du dépôt. | `git status` |
| `bit restore <file>` | Restaure un fichier supprimé/modifié. | `git restore` |
| `bit sha <file>` | Calcule le checksum SHA256 d'un fichier. | N/A |

## Synchronisation

| Commande | Description | Alias Git approx. |
|----------|-------------|-------------------|
| `bit copy <url>` | Clone un dépôt distant. | `git clone` |
| `bit pull` | Récupère et fusionne les changements distants. | `git pull` |
| `bit sends` | Envoie les commits locaux vers le serveur. | `git push` |

## Branches & Tags

| Commande | Description |
|----------|-------------|
| `bit create-branch <name>` | Crée une nouvelle branche locale et distante. |
| `bit switch <name>` | Bascule sur une autre branche. |
| `bit tag <name>` | Crée un tag sur le commit courant. |
| `bit mall` | Affiche l'historique des commits (log graph). |

## Bitbucket Avancé

| Commande | Description |
|----------|-------------|
| `bit merge-create <src> <dst> <msg>` | Crée une Pull Request. |
| `bit merge-now <id>` | Fusionne une Pull Request existante. |
| `bit pr-list` | Liste les PR ouvertes. |
| `bit pr-view <id>` | Affiche les détails d'une PR. |
| `bit ci` | Interface de gestion des Pipelines (voir [[CI-CD]]). |

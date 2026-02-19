# Bienvenue sur Bit CLI

![Bit Logo](https://raw.githubusercontent.com/gopu-inc/bit/main/logo.png)

**Bit** est un client CLI moderne et puissant conçu spécifiquement pour **Bitbucket**. Il simplifie votre workflow Git en intégrant nativement les fonctionnalités de Bitbucket (Pipelines, Pull Requests, Issues) directement dans votre terminal.

> **Pourquoi Bit ?** Contrairement à Git standard, Bit comprend le contexte de Bitbucket. Plus besoin de quitter le terminal pour gérer une PR ou vérifier un pipeline.

## 🚀 Installation Rapide

Installez la dernière version stable en une ligne de commande :

```bash
# Via cURL (Recommandé)
curl -fsSL https://raw.githubusercontent.com/gopu-inc/bit/main/script/bitup-sh | sudo sh
```

Ou consultez le [[Guide d'installation complet|Installation]].

## ✨ Fonctionnalités Clés

*   **Authentification simplifiée** : Connexion OAuth sécurisée.
*   **Workflow intégré** : Clone, commit et push (`sends`) optimisés.
*   **Pull Requests** : Création, review et merge sans navigateur.
*   **CI/CD** : Pilotage et logs des Bitbucket Pipelines en temps réel.
*   **Multi-plateforme** : Compatible Linux (x86_64, ARM64), macOS et Windows (WSL).

## 📚 Documentation

1.  [[Guide de démarrage|Getting-Started]] - Vos premiers pas en 5 minutes.
2.  [[Commandes|Commands]] - Référence complète des commandes.
3.  [[CI/CD & Pipelines|CI-CD]] - Gérer l'intégration continue.
4.  [[Dépannage|Troubleshooting]] - Résolution des problèmes courants.

---
*Dernière version stable : v1.0.2*


---

### 2. Installation (`Installation.md`)

# 📦 Guide d'Installation

## Méthode Automatique (Recommandée)

Le script d'installation détecte automatiquement votre architecture et installe les dépendances nécessaires.

```bash
# Avec cURL
curl -fsSL https://raw.githubusercontent.com/gopu-inc/bit/main/script/bitup-sh | sudo sh

# Avec Wget
wget -qO- https://raw.githubusercontent.com/gopu-inc/bit/main/script/bitup-sh | sudo sh
```

Une fois installé, vérifiez la version :
```bash
bit --version
```

---

## Installation Manuelle (Binaires)

Si vous préférez installer manuellement, téléchargez le binaire correspondant à votre architecture :

| Architecture | Fichier | Lien de téléchargement |
|:-------------|:--------|:-----------------------|
| **Linux x86_64** | `bit-linux-x86_64` | [Télécharger](https://github.com/gopu-inc/bit/releases/latest/download/bit-linux-x86_64) |
| **Linux ARM64** | `bit-linux-aarch64` | [Télécharger](https://github.com/gopu-inc/bit/releases/latest/download/bit-linux-aarch64) |
| **Linux x86** | `bit-linux_x86.tar.gz` | [Télécharger](https://github.com/gopu-inc/bit/releases/latest) |

### Procédure manuelle

1.  Téléchargez le binaire.
2.  Rendez-le exécutable.
3.  Déplacez-le dans votre PATH.

Exemple pour Linux x64 :
```bash
# 1. Télécharger
curl -L -o bit https://github.com/gopu-inc/bit/releases/latest/download/bit-linux-x86_64

# 2. Permissions
chmod +x bit

# 3. Installation
sudo mv bit /usr/local/bin/bit
```

---

## Compilation depuis les sources

Pour les développeurs souhaitant contribuer ou compiler une version spécifique.

**Prérequis :** `gcc`, `make`, `libcurl`, `git`.

```bash
# 1. Cloner le dépôt
git clone https://github.com/gopu-inc/bit.git
cd bit

# 2. Compiler
make release

# 3. Installer
sudo cp bin/bit /usr/local/bin/
```

## Désinstallation

Pour supprimer Bit de votre système :

```bash
sudo rm /usr/local/bin/bit
rm -rf ~/.bitup
```

---

### 3. Guide de Démarrage (`Getting-Started.md`)

Le tutoriel pas-à-pas pour les nouveaux utilisateurs.

« 
M
# 🏁 Premiers Pas avec Bit

Ce guide vous accompagne de l'authentification jusqu'à votre premier déploiement.

## 1. Authentification

Avant toute chose, connectez Bit à votre compte Bitbucket.

```bash
bit login
```
*Il vous sera demandé votre `Client Key` et `Client Secret` (disponibles dans vos paramètres Bitbucket).*

Pour vérifier que vous êtes connecté :
```bash
bit whoami
```

## 2. Cloner un projet

Utilisez la commande `copy` (équivalent de clone) :

```bash
bit copy https://bitbucket.org/utilisateur/mon-projet.bit
cd mon-projet
```

## 3. Workflow Quotidien

Voici le cycle de vie standard d'une modification :

### A. Créer une branche
Ne travaillez jamais directement sur `main`.
```bash
bit create-branch feature/nouvelle-page
bit switch feature/nouvelle-page
```

### B. Sauvegarder les modifications
```bash
# Ajouter les fichiers modifiés
bit add .

# Créer un commit
bit commit -m "Ajout de la page d'accueil"
```

### C. Envoyer vers Bitbucket
Bit utilise `sends` (au lieu de push) pour envoyer vos modifications.
```bash
bit sends
```

## 4. Pull Requests

Une fois votre code envoyé, créez une PR directement depuis le terminal :

```bash
bit merge-create feature/nouvelle-page main "Description de ma fonctionnalité"
```

Vous pouvez ensuite fusionner la PR si elle est approuvée :
```bash
# Remplacez 123 par l'ID de votre PR
bit merge-now 123
```

---

### 4. Liste des Commandes (`Commands.md`)


# 📖 Référence des Commandes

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
```

---

### 5. CI/CD & Pipelines (`CI-CD.md`)

Mise en valeur de la fonctionnalité phare.

```markdown
# 🔄 Intégration Continue (CI/CD)

Bit s'intègre profondément avec **Bitbucket Pipelines**, vous permettant de surveiller et contrôler vos builds sans quitter le terminal.

## Initialisation

Si votre projet n'a pas encore de pipeline, générez une configuration de base :

```bash
bit ci --init
```
*Cela crée un fichier `.bitbucket/workflows/main.yml`.*

## Commandes CI

### Lancer et Surveiller

| Commande | Action |
|----------|--------|
| `bit ci` | Affiche le statut du dernier pipeline de la branche actuelle. |
| `bit ci --stream` | Affiche les logs en direct (streaming). |
| `bit ci --wait` | Bloque le terminal jusqu'à la fin du build (utile pour les scripts). |

### Gestion

```bash
# Lister l'historique des pipelines
bit ci --list

# Voir les détails d'un pipeline spécifique (ID)
bit ci --id 1234

# Télécharger les artefacts de build
bit ci --artifacts

# Télécharger les logs complets
bit ci --download-logs
```

## Exemple de configuration

Voici un exemple de fichier de configuration compatible avec Bit :

```yaml
image: atlassian/default-image:3

pipelines:
  default:
    - step:
        name: Build & Test
        script:
          - make release
          - ./bin/bit --version
```
```

---

### 6. Dépannage & FAQ (`Troubleshooting.md`)

Support utilisateur.

```markdown
# 🔧 Dépannage et FAQ

## Problèmes Courants

### 🔴 `bit: command not found`
**Cause :** Le binaire n'est pas dans votre PATH système.
**Solution :**
```bash
export PATH=$PATH:/usr/local/bin
# Ajoutez cette ligne à votre ~/.bashrc ou ~/.zshrc pour la rendre permanente
```

### 🔴 Erreur d'authentification (401/403)
**Cause :** Token expiré ou credentials invalides.
**Solution :**
1. Supprimez la configuration : `rm -rf ~/.bitup`
2. Reconnectez-vous : `bit login`

### 🔴 `bit sends` échoue
**Cause :** Conflit avec la branche distante ou permissions insuffisantes.
**Diagnostic :**
Utilisez le mode verbeux pour voir l'erreur exacte :
```bash
bit sends --verbose

```
## FAQ

**Q: Bit est-il compatible avec GitHub ou GitLab ?**
R: Non, Bit est optimisé exclusivement pour l'API de Bitbucket.

**Q: Où sont stockés mes identifiants ?**
R: Ils sont stockés localement de manière sécurisée dans `~/.bitup/config` avec des permissions restreintes (600).

**Q: Comment activer les logs de debug ?**
R: Définissez la variable d'environnement : `export BITUP_DEBUG=1`.


---

### 7. Barre latérale (`_Sidebar.md`)
# 📌 Navigation

*   **[[Accueil|Home]]**
*   [[Installation]]
*   [[Guide de démarrage|Getting-Started]]
*   [[Commandes|Commands]]
*   [[CI/CD & Pipelines|CI-CD]]
*   [[Dépannage & FAQ|Troubleshooting]]
*   [[Contribuer|Contributing]]

---

### Liens Utiles
*   [Dépôt GitHub](https://github.com/gopu-inc/bit)
*   [Signaler un Bug](https://github.com/gopu-inc/bit/issues)
*   [Discussions](https://github.com/gopu-inc/bit/discussions)
```


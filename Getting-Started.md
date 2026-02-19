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
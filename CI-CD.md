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

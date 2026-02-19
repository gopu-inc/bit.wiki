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



# 🏛 Contributing - Le Standard Gopu

> **"We don't just write code. We craft tools that empower developers."**

Bienvenue dans le cœur du réacteur. Vous êtes ici parce que vous faites partie de l'élite technique de **Gopu Inc** et que vous vous apprêtez à améliorer `bit`, notre vaisseau amiral CLI.

Contribuer à `bit`, c'est accepter une exigence : celle de la performance absolue, de la fiabilité sans faille et de l'élégance du langage C.

---

## 🧬 L'ADN de l'Ingénierie Gopu

Chez Gopu Inc, nous ne tolérons pas le "à peu près". Notre code doit respecter trois piliers fondamentaux :

1.  **Vitesse Supersonique** : `bit` doit démarrer instantanément. Chaque milliseconde compte. Pas de bloatware.
2.  **Robustesse de Fer** : Nous gérons la mémoire manuellement. Chaque `malloc` a son `free`. Les fuites de mémoire (memory leaks) sont interdites.
3.  **Simplicité Unix** : Une fonction = une responsabilité. Le code doit être lisible, maintenable et modulaire.

---

## ⚔️ Le Workflow "Dogfooding"

Nous utilisons `bit` pour développer `bit`. C'est notre preuve de concept ultime.

### 1. Stratégie de Branches
Ne touchez jamais à `main` directement.

*   `feature/nom-feature` : Pour les nouvelles fonctionnalités (ex: `feature/new-auth`).
*   `fix/nom-bug` : Pour les corrections (ex: `fix/memory-leak-login`).
*   `perf/optimisation` : Pour l'amélioration des performances.

### 2. Standards de Code (C99/C11)

Le style de code n'est pas une suggestion, c'est la loi.

*   **Indentation** : 4 espaces. Pas de tabulation.
*   **Nommage** : `snake_case` pour les variables et fonctions (ex: `bit_auth_login`).
*   **Commentaires** : Expliquez le *POURQUOI*, pas le *COMMENT*. Le code explique le comment.
*   **Sécurité** : Jamais de `strcpy` ou `strcat`. Utilisez `snprintf` et les fonctions sécurisées.

```c
/* ❌ MAUVAIS */
char* get_token() {
    char* t = malloc(100); // Magic number + pas de check null
    strcpy(t, "token");    // Unsafe
    return t;
}

/* ✅ STANDARD GOPU */
char* bit_get_token(void) {
    char* token = calloc(BIT_MAX_TOKEN_SIZE, sizeof(char));
    if (!token) {
        fprintf(stderr, "Fatal: Memory allocation failed\n");
        exit(EXIT_FAILURE);
    }
    snprintf(token, BIT_MAX_TOKEN_SIZE, "%s", "secure_token");
    return token;
}
```

---

## 🚀 Processus de Contribution

### Étape 1 : Initialisation
```bash
bit copy https://bitbucket.org/gopu-inc/bit.bit
cd bit
bit create-branch feature/ma-super-feature
```

### Étape 2 : Développement & Tests
Avant de commiter, assurez-vous que le projet compile sans aucun warning.

```bash
make clean
make release
# Si ça compile, on teste
./bin/bit --version
```

### Étape 3 : Le Commit Parfait
Vos messages de commit doivent suivre la convention **Conventional Commits** :

*   `feat: ajout du support OAuth2`
*   `fix: correction du crash sur Linux ARM`
*   `docs: mise à jour du wiki`
*   `refactor: nettoyage du module auth.c`

```bash
bit add .
bit commit -m "feat: implémentation du nouveau système de logs"
```

### Étape 4 : La Pull Request
Poussez votre travail avec fierté.

```bash
bit sends
bit merge-create feature/ma-super-feature main "Feat: Nouveau système de logs"
```

---

## 🛡 La "Code Review" Gopu

Une PR ne sera fusionnée que si elle coche toutes les cases :

- [ ] **Compilation** : `make release` passe sans erreur ni warning (`-Wall -Wextra`).
- [ ] **Mémoire** : Aucun leak détecté via Valgrind.
- [ ] **Style** : Le code est propre, aéré et commenté.
- [ ] **Impact** : La modification apporte une valeur réelle à l'utilisateur.

---

## 🏆 Devenez une Légende

Chaque ligne de code que vous écrivez ici sera exécutée sur des milliers de serveurs et d'ordinateurs. Vous ne codez pas juste un outil, vous codez l'infrastructure de demain.
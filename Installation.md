# 📦 Guide d'Installation

Bit est un outil CLI multi-plateforme conçu pour s'exécuter sur **Linux** (x86_64, ARM64), **macOS** et **Windows** (via WSL).

Choisissez la méthode qui convient le mieux à votre environnement.

---

## 🚀 Méthode 1 : Script Automatique (Recommandé)

C'est la méthode la plus simple. Le script détecte votre architecture, télécharge la dernière version stable et l'installe dans `/usr/local/bin`.

**Avec cURL :**
```bash
curl -fsSL https://raw.githubusercontent.com/gopu-inc/bit/main/script/bitup-sh | sudo sh
```

**Avec Wget :**
```bash
wget -qO- https://raw.githubusercontent.com/gopu-inc/bit/main/script/bitup-sh | sudo sh
```

> **Note :** Les privilèges `sudo` sont requis pour déplacer le binaire dans le dossier système.

---

## 🛠 Méthode 2 : Installation Manuelle (Binaires)

Si vous ne souhaitez pas utiliser le script automatique, vous pouvez télécharger directement le binaire correspondant à votre système.

### 1. Télécharger le binaire

| Plateforme | Architecture | Fichier | Lien de téléchargement |
|:-----------|:-------------|:--------|:-----------------------|
| **Linux** | x86_64 (Standard) | `bit-linux-x86_64` | [Télécharger](https://github.com/gopu-inc/bit/releases/latest/download/bit-linux-x86_64) |
| **Linux** | ARM64 (Raspberry Pi, AWS Graviton) | `bit-linux-aarch64` | [Télécharger](https://github.com/gopu-inc/bit/releases/latest/download/bit-linux-aarch64) |
| **Linux** | x86 (32-bit) | `bit-linux_x86.tar.gz` | [Télécharger](https://github.com/gopu-inc/bit/releases/latest) |

### 2. Installer

Exemple pour **Linux x64** :

```bash
# 1. Télécharger
curl -L -o bit https://github.com/gopu-inc/bit/releases/latest/download/bit-linux-x86_64

# 2. Rendre exécutable
chmod +x bit

# 3. Déplacer dans le PATH
sudo mv bit /usr/local/bin/bit
```

---

## 🏗 Méthode 3 : Compiler depuis les sources

Cette méthode est destinée aux développeurs ou aux distributions Linux spécifiques (Alpine, Arch, etc.).

### Prérequis
*   `git`
*   `gcc` ou `clang`
*   `make`
*   `libcurl` (libcurl4-openssl-dev sur Debian/Ubuntu)

### Instructions

```bash
# 1. Cloner le dépôt
git clone https://github.com/gopu-inc/bit.git
cd bit

# 2. Compiler (Mode Release)
make release

# 3. Installer
sudo cp bin/bit /usr/local/bin/
```

---

## ✅ Vérification

Une fois installé, vérifiez que tout fonctionne correctement :

```bash
bit --version
```
*Devrait afficher quelque chose comme : `bit version 1.0.2`*

### Prochaine étape
Configurez votre compte Bitbucket :

```bash
bit login
```

---

## 🗑 Désinstallation

Si vous devez supprimer Bit de votre système :

```bash
# 1. Supprimer le binaire
sudo rm /usr/local/bin/bit

# 2. Supprimer la configuration locale et les caches
rm -rf ~/.bitup
```

---

## ❓ Problèmes courants

**Erreur : `bit: command not found`**
*   Assurez-vous que `/usr/local/bin` est bien dans votre variable `$PATH`.
*   Essayez de recharger votre shell : `source ~/.bashrc` ou `source ~/.zshrc`.

**Erreur de permissions (`Permission denied`)**
*   Assurez-vous d'avoir utilisé `sudo` lors de l'installation.
*   Vérifiez les droits d'exécution : `ls -l /usr/local/bin/bit`. Il doit avoir `x` (exécutable).

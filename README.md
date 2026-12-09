<p align="center">
  <img src="https://raw.githubusercontent.com/tayloune43-gif/talven-linux/main/config/includes.chroot/usr/share/pixmaps/talven/wallpaper.svg" alt="Talven Linux, Debian 13 et XFCE" width="100%">
</p>

<h1 align="center">Talven Linux</h1>
<p align="center"><strong>Une base simple. À vous de choisir la suite.</strong></p>
<p align="center">Distribution Linux bêta basée sur Debian 13 · XFCE · ISO live x86_64</p>

<p align="center">
  <a href="https://github.com/tayloune43-gif/talven-linux/releases/tag/v0.1.0-beta.1">Télécharger la bêta</a> ·
  <a href="https://github.com/tayloune43-gif/talven-linux/actions/workflows/build-iso.yml">Voir les builds</a> ·
  <a href="https://github.com/tayloune43-gif/talven-linux/issues">Signaler un problème</a>
</p>

<p align="center">
  <a href="https://github.com/tayloune43-gif/talven-linux/actions/workflows/build-iso.yml"><img alt="Build ISO" src="https://github.com/tayloune43-gif/talven-linux/actions/workflows/build-iso.yml/badge.svg"></a>
  <a href="https://github.com/tayloune43-gif/talven-linux/releases/tag/v0.1.0-beta.1"><img alt="Version bêta" src="https://img.shields.io/badge/version-0.1.0--beta.1-6685ff"></a>
  <a href="https://github.com/tayloune43-gif/talven-linux/blob/main/LICENSE"><img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-51e0c2"></a>
</p>

**Talven Linux est une distribution Linux expérimentale pour PC 64 bits, construite avec Debian 13 « trixie », le bureau XFCE et des paquets précompilés.** Elle démarre en session live et propose Calamares ainsi que l’installateur Debian en mode live. Talven est un projet bêta : les installateurs et la compatibilité avec du matériel réel restent à valider.

> **En bref :** Talven Linux = Debian 13 + XFCE + ISO live personnalisée, avec une installation rapide à partir de paquets binaires. Architecture visée : x86_64 (amd64).

## Télécharger Talven Linux Beta 1

La [Release Talven Linux Beta 1](https://github.com/tayloune43-gif/talven-linux/releases/tag/v0.1.0-beta.1) contient les informations de version et le lien de téléchargement de l’ISO.

**Téléchargement de l’ISO :** [artefact du build GitHub Actions #17](https://github.com/tayloune43-gif/talven-linux/actions/runs/48348584681/artifacts/16307842087). Il s’agit d’un artefact temporaire qui expire le **23 décembre 2026**. L’archive dépasse la limite de taille d’un fichier de Release GitHub; la page Release explique ce point.

Essaie d’abord l’image dans une machine virtuelle. Avant toute installation sur un vrai PC, sauvegarde tes fichiers : le disque choisi par un installateur peut être effacé.

## Ce que contient la bêta

- **Session live XFCE** pour découvrir le bureau avant installation.
- **Calamares**, installateur graphique avec les réglages Debian.
- **Installateur Debian en mode live**, avec ses options accessibles au démarrage.
- **Fond d’écran et logo Talven**, ainsi qu’un logo ASCII pour Fastfetch.
- **Image live hybride x86_64** créée automatiquement par GitHub Actions.

Les menus d’installation, l’installation complète et le fonctionnement sur différentes machines n’ont pas encore été validés de bout en bout. L’assistant de sélection de composants façon Archinstall est une piste pour la suite, pas une fonction déjà livrée.

## Compatibilité et pilotes

Cette version vise les ordinateurs **x86_64 (amd64)** et utilise les pilotes libres disponibles dans Debian. La prise en charge du Wi-Fi, du matériel récent et des cartes graphiques dépend de chaque appareil et doit être testée. Les pilotes propriétaires NVIDIA ne sont pas inclus.

## Comment Talven est construite

Talven est basée sur **Debian 13 « trixie »** et assemblée avec **live-build**. L’installation utilise des paquets binaires précompilés : l’ordinateur n’a pas à compiler tout le système.

Talven **n’est pas une distribution Linux From Scratch (LFS)**. LFS construit un système à partir du code source; Talven personnalise une base Debian pour obtenir une image live plus simple à essayer et à installer.

## Construire l’image

Les sources de configuration et le workflow sont dans ce dépôt. Pour relancer la construction, ouvre [GitHub Actions — Build ISO](https://github.com/tayloune43-gif/talven-linux/actions/workflows/build-iso.yml) et sélectionne **Run workflow**, ou pousse une modification sur la branche principale. À la fin d’un build réussi, GitHub publie l’archive talven-linux-amd64-iso dans la section **Artifacts** du build.

- [Configuration de l’image](https://github.com/tayloune43-gif/talven-linux/tree/main/auto)
- [Liste des paquets](https://github.com/tayloune43-gif/talven-linux/tree/main/config/package-lists)
- [Workflow de construction](https://github.com/tayloune43-gif/talven-linux/blob/main/.github/workflows/build-iso.yml)

## État du projet

Talven Linux est en **bêta publique**. Le build de l’image réussit, mais les installateurs, le démarrage UEFI/BIOS sur différents appareils et les périphériques doivent encore être vérifiés. Les retours sont bienvenus dans les [Issues GitHub](https://github.com/tayloune43-gif/talven-linux/issues).

### Foire aux questions

**Talven est-elle basée sur LFS ?**  
Non. Talven utilise Debian 13 et ses paquets binaires; elle n’est pas LFS.

**Peut-on installer Talven comme Archinstall ?**  
La bêta fournit Calamares et l’installateur Debian. Elle n’a pas encore d’assistant Talven qui permet de choisir des groupes de composants comme Archinstall.

**Sur quels ordinateurs fonctionne-t-elle ?**  
L’image vise les processeurs x86_64. La compatibilité de chaque ordinateur n’est pas garantie; teste l’image en machine virtuelle et partage les résultats avant une installation.

**L’ISO est-elle prête pour un usage quotidien ?**  
Non. C’est une préversion de test et l’installation sur du matériel réel n’a pas encore été validée.

## English summary

**Talven Linux is an experimental Debian 13 (Trixie) based Linux distribution for x86_64 PCs.** It ships an XFCE live desktop, a customized live ISO, Calamares, and Debian’s live installer. Talven uses prebuilt Debian packages; it is not Linux From Scratch (LFS). This beta has not been fully tested on real hardware. The current ISO is available through the temporary GitHub Actions artifact linked above.

## Licence

Les fichiers propres à Talven sont sous licence [MIT](LICENSE). Debian, XFCE, Calamares et les autres composants gardent leurs propres licences.

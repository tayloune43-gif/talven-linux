# Talven Linux

**Une base simple. À vous de choisir la suite.**

Talven est un prototype de distribution Linux de bureau personnalisable. Le profil de départ propose XFCE, une session live et Calamares comme installateur graphique, avec des paquets binaires : le PC n’a rien à compiler pendant l’installation.

## Base technique

Le projet s’inspire de l’approche pédagogique de Linux From Scratch, sans prétendre être LFS. Une véritable construction LFS compile les composants depuis leurs sources. Pour viser une installation rapide, Talven utilise Debian 13 « trixie » et live-build pour assembler des paquets précompilés. Les dépôts et mises à jour sont ceux de Debian dans ce prototype.

## Projet

- Image live hybride pour PC x86_64, construite par GitHub Actions.
- Bureau XFCE et outils de base.
- Calamares prévu comme installateur.
- Logo et fond d’écran SVG personnalisés.
- Logo ASCII Talven pour Fastfetch.

C’est un prototype : le démarrage UEFI/BIOS et l’installateur doivent être testés dans une machine virtuelle avant toute installation sur un PC.

## ISO

L’action **Build ISO** construit l’image et la publie comme artefact de workflow. Le projet vient d’être créé et aucune ISO n’a encore été construite.

## Licence

Les fichiers propres à Talven sont sous licence MIT. Debian, XFCE, Calamares et les autres composants gardent leurs propres licences.

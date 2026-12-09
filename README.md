# Talven Linux Beta 1

**Une base simple. À vous de choisir la suite.**

Talven Linux est une distribution Linux de bureau en version bêta, basée sur Debian 13 « trixie ». Elle propose un bureau XFCE, une session live et une image d’installation pour PC 64 bits. Les logiciels sont fournis sous forme de paquets précompilés : l’installation ne compile pas le système sur votre ordinateur.

[![Build ISO](https://github.com/tayloune43-gif/talven-linux/actions/workflows/build-iso.yml/badge.svg)](https://github.com/tayloune43-gif/talven-linux/actions/workflows/build-iso.yml)

## Téléchargement

L’ISO bêta est publiée dans les artefacts du dernier build réussi : ouvrez [GitHub Actions](https://github.com/tayloune43-gif/talven-linux/actions/workflows/build-iso.yml), choisissez un build terminé avec succès, puis téléchargez **talven-linux-amd64-iso** dans la section Artifacts. Ces artefacts expirent après un délai limité. Une version durable sera publiée dans les Releases après validation du build.

## Installation

L’image est conçue pour les PC x86_64 (amd64). Elle contient une session live XFCE, Calamares comme installateur graphique, et l’installateur Debian en mode live pour les options d’installation au démarrage. Les choix affichés dépendent du menu de démarrage généré : vérifiez-les dans une machine virtuelle avant de l’utiliser sur un vrai ordinateur.

Démarrez sur la clé USB, essayez d’abord la session live, puis lancez l’installateur depuis le bureau. Sauvegardez vos fichiers avant toute installation : une installation peut effacer le disque sélectionné.

## Personnalisation et identité

- Bureau XFCE avec fond d’écran Talven fourni et configuré par défaut.
- Logo Talven au format SVG.
- Configuration Fastfetch avec logo ASCII Talven.
- Image live hybride pour démarrer depuis une clé USB ou une machine virtuelle.

## Base technique

Talven s’inspire de l’approche pédagogique de Linux From Scratch, mais **n’est pas une distribution LFS**. LFS construit le système depuis les sources; Talven assemble des paquets binaires Debian avec live-build pour éviter une longue compilation lors de l’installation. Debian fournit le système de base, les dépôts et les mises à jour.

La bêta vise les PC 64 bits courants et s’appuie sur les pilotes libres inclus dans Debian. Le matériel particulier, le Wi-Fi et les cartes graphiques peuvent demander des essais supplémentaires. Aucun pilote propriétaire NVIDIA n’est préinstallé.

## État du projet

Talven est un projet bêta public, en développement. L’image, le démarrage UEFI/BIOS et les deux parcours d’installation doivent être testés avant de recommander l’installation sur du matériel réel. Les retours et rapports de bugs sont les bienvenus dans les [Issues](https://github.com/tayloune43-gif/talven-linux/issues).

## Mots-clés

Talven Linux, distribution Linux française, Debian 13, XFCE, live ISO, installateur graphique, Calamares, installateur guidé, Linux pour débutants, x86_64, open source.

## Licence

Les fichiers propres à Talven sont sous licence MIT. Debian, XFCE, Calamares et les autres composants gardent leurs propres licences.

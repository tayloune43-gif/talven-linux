# Contribuer à Talven Linux

Talven est une bêta publique construite sur Debian 13 avec live-build. Les retours et contributions sont bienvenus; aucune compatibilité matérielle n’est garantie.

## Signaler un problème

Ouvre une issue GitHub et indique :

- la version de Talven et le lien du build utilisé;
- si le test a été fait dans une machine virtuelle ou sur un PC;
- le modèle du PC, le processeur, la carte graphique et la carte Wi-Fi si connus;
- le mode de démarrage (UEFI ou BIOS), les étapes suivies et le message d’erreur exact;
- ce qui s’est passé et ce que tu attendais.

Ne joins pas de mot de passe, clé privée ou information personnelle. Masque les numéros de série et les adresses réseau dans les captures et journaux.

## Proposer une modification

1. Crée une branche à partir de `main`.
2. Fais une modification ciblée et explique son but.
3. Vérifie les fichiers modifiés et le résultat du build ISO GitHub Actions.
4. Ouvre une pull request en décrivant les changements et les vérifications faites.

Les changements du système doivent rester compatibles avec Debian 13 et `live-build`. Ne présente pas une fonction ou un parcours d’installation comme vérifié tant qu’il n’a pas été testé. Talven n’est pas Linux From Scratch et ne compile pas les paquets sur l’ordinateur de l’utilisateur.

## Organisation du dépôt

- `auto/` : configuration automatique de `live-build`.
- `config/` : paquets, réglages et fichiers ajoutés à l’image.
- `.github/workflows/` : construction de l’ISO et automatisations GitHub.
- `index.html` et `sitemap.xml` : site public du projet.

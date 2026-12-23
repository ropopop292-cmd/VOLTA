# Volta Executor — mises à jour

Canal officiel des versions de **Volta Executor** (application Windows).

L'application embarque ce dépôt : la page **Mises à jour** interroge automatiquement la dernière release publiée ici et la compare à la version installée. Si une version plus récente existe, elle propose le téléchargement (archive `.zip` avec vérification SHA-256) puis l'installation en un clic : l'application se ferme, remplace ses fichiers et redémarre à jour.

## Pour les utilisateurs

Rien à configurer. Dans Volta Executor → **Mises à jour** → **Vérifier les mises à jour**.

## Publier une nouvelle version (côté dépôt de développement)

1. Incrémenter `version` dans `electron/package.json` (ex. `1.0.1`).
2. Reconstruire : `package_electron.bat` (produit `dist\Volta Executor\`).
3. Publier : `release_github.bat` → crée l'archive `Volta-Executor-<version>.zip` et la release GitHub `v<version>` sur `ropopop292-cmd/VOLTA`.

Chaque release doit contenir une archive `.zip` dont la racine (ou un unique sous-dossier) contient `Volta Executor.exe` — c'est ce que l'application télécharge et installe.

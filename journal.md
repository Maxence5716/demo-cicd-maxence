## TP 07

| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   | 11:28 | 45s   | —           |
| 1er run | 11:29 | 16s (20s total) | https://github.com/Maxence5716/demo-cicd-maxence/actions/runs/49518911461 |
| 2e run  | 09:00 | 17s (28s total) | https://github.com/Maxence5716/demo-cicd-maxence/actions/runs/49518911461 |

- **Cache 1er run :** `maven cache is not found`
- **Cache 2e run :** `Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f`
- **Cause :** Le premier run ne disposait d'aucun cache et l'a créé en fin de job, alors que le second a restauré l'archive existante (~23 MB) ; le projet étant très léger, les deux durées restent proches (le temps de téléchargement/restauration du cache s'équilibre).

### Étape 7 — Échec volontaire (release 25)

- **Prédiction :** Seule la branche `build (25)` compilera, car JDK 21 ne supporte pas la cible de compilation Java 25.
- **Message d'erreur exact (`build (21)`) :** `[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]`

### Étape 10 — Upload sans fichier

- **Prédiction :** Le job sera vert (avec un warning, car `if-no-files-found` vaut `warn` par défaut) et le run ne contiendra aucun artifact.
- **Ligne affichée :** `No files were found with the provided path: dossier-inexistant/*.jar. No artifacts will be uploaded.`
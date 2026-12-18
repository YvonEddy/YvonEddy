# Your Takalo Online · Vérifier la démo Oracle Cloud

[English version](#english)

Ces commandes s’exécutent dans un terminal sur le poste Linux Mint configuré pour administrer YTO. Elles utilisent des scripts installés dans le dossier personnel, avec un accès SSH privé via Tailscale. Le PC peut rester éteint entre deux contrôles. Les tâches planifiées tournent sur Oracle.

## Vérifications sans déploiement

| Commande | Quand l’utiliser |
| --- | --- |
| `~/yto-check` | Retrouver le lien Cloudflare actuel et vérifier la page d’accueil, les annonces, une fiche, une photo et le blocage de l’administration. Tester aussi le lien ngrok. |
| `~/yto-check --detail` | Afficher les services systemd et les conteneurs Docker, y compris ceux qui sont arrêtés. |
| `~/yto-check --strict` | Faire échouer le contrôle en cas d’alerte secondaire, même si le site principal répond. |
| `~/yto-auto` | Consulter les minuteurs, les sauvegardes PostgreSQL, les anomalies, le lien public et la progression de la compilation initiale. |
| `~/yto-sync --voir` | Comparer la version déployée avec le dernier commit GitHub de la branche `implementation`. |

### Comment lire le diagnostic

- **Le site répond sur Oracle, mais le lien public échoue.** Vérifier le tunnel et l’adresse affichée. Le code `ERR_NGROK_727` indique un quota mensuel de requêtes épuisé. Cloudflare peut rester accessible.
- **Le site échoue aussi sur Oracle.** Consulter `~/yto-check --detail` et vérifier en priorité `web`, `api` et `postgres`. Le conteneur ponctuel `migrate` peut afficher `Exited (0)` après une migration réussie.
- **La synchronisation semble bloquée.** Comparer les versions avec `~/yto-sync --voir`, puis consulter les minuteurs avec `~/yto-auto`.

Pour récupérer le code de sortie dans un script shell, exécuter les deux lignes à la suite.

```bash
~/yto-check --strict
echo $?
```

| Code | Signification |
| --- | --- |
| `0` | Contrôles réussis. En mode normal, une alerte secondaire peut subsister. |
| `1` | Incident détecté ou alerte secondaire en mode strict. |
| `2` | Diagnostic incomplet. Vérifier Tailscale, SSH et Docker. |

## Compilation et publication

Ces commandes déclenchent du travail sur Oracle. Elles ne sont pas nécessaires pour consulter l’état du site.

- `~/yto-sync --test` lance les tests et la compilation sans publier.
- `~/yto-sync` demande une synchronisation. Si la branche a avancé, cette opération peut déployer la nouvelle version. Vérifier ensuite la version avec `~/yto-sync --voir` et le site avec `~/yto-check`.

## English

These commands use project-specific scripts installed on the Linux Mint administration computer. They require private SSH access over Tailscale. The scheduled tasks run on Oracle Cloud independently of this computer.

| Command | Purpose |
| --- | --- |
| `~/yto-check` | Find the current Cloudflare link and test the catalogue, listing details, a photo, admin access restrictions and the secondary ngrok link. |
| `~/yto-check --detail` | Include systemd services and Docker containers, including stopped ones. |
| `~/yto-check --strict` | Treat secondary warnings as failures. Exit codes are `0` for success, `1` for a failed check and `2` for an incomplete diagnosis. |
| `~/yto-auto` | Review timers, PostgreSQL backups, recent issues and the initial build log. |
| `~/yto-sync --voir` | Compare the deployed version with the latest GitHub commit on `implementation`. |

If the catalogue works on Oracle but the public link fails, check the tunnel first. An ngrok `ERR_NGROK_727` means the monthly request limit has been reached. A migration container showing `Exited (0)` has completed successfully.

**Deployment controls** · `~/yto-sync --test` starts a test build without publishing. Running `~/yto-sync` can deploy changes. Verify the resulting version and public site after the job finishes.

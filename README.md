# TP 08 · Reprise en main du SI de Méridiane Conseil

TSSR · Module 08 « Sécuriser les accès et administrer les identités » · 2 jours · 13 apprenants (1 chef de projet, 12 techniciens)

Une connexion suspecte a été détectée sur le compte d'un ancien salarié. L'équipe sécurise les accès. **Ce qui n'est pas dans ce dépôt n'existe pas.**

> Entreprise, personnes, adresses et journaux sont fictifs.

## Démarrer

1. Lire le [wiki](../../wiki), puis [CONTRIBUTING.md](CONTRIBUTING.md) et [docs/conventions.md](docs/conventions.md).
2. Cloner le dépôt et créer sa branche : `git switch -c tXX-sujet`.
3. Pour les tâches Docker : `cp .env.example .env`, puis `docker compose -f docker/compose.yaml --env-file .env up -d`.

## Arborescence

| Dossier | Contenu | Tâches |
|---|---|---|
| `scripts/ad` | UO, comptes, groupes | T01, T02 |
| `scripts/partages` | Partages et droits NTFS | T03 |
| `gpo` | Sauvegardes et rapports de GPO | T04, T05 |
| `entra` | Synchronisation, MFA, accès conditionnel | T06, T07 |
| `pki` | Procédures et certificats publics | T08 |
| `docker` | HTTPS et DMZ | T09, T10 |
| `scripts/pare-feu` | Règles de filtrage | T11 |
| `scripts/journaux` | Analyse de l'incident | T12 |
| `docs` | Conventions, matrices, tests, suivi | Tous |
| `data` | Personnel et journal de l'incident | T02, T12 |

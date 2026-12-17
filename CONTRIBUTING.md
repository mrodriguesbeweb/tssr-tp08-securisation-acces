# Règles de travail Git

1. Une carte Trello = une branche `tXX-sujet` = une pull request.
2. Jamais de commit direct sur `main`.
3. Messages : `T04: ajoute la politique de verrouillage`.
4. Avant d'ouvrir la PR : `git fetch` puis `git merge origin/main`, et résoudre les conflits.
5. Un pair relit (commentaire dans la PR), le chef approuve et fusionne.
6. Aucun mot de passe, clé privée, `.env` ou export contenant un secret. Un secret poussé est considéré compromis : on le change, puis on le signale au chef.

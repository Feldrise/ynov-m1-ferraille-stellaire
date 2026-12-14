# Séance 5 : deux services, une queue, un Incident de Cycle

Lundi 8 février 2027. Le déroulé de la journée est dans le support « Séance 5 », sur Moodle : c'est celui qui est projeté, et il renvoie vers chaque énoncé ci-dessous.

| Bloc | Énoncé |
|---|---|
| Atelier asynchrone, en binôme | [La Vente conclue traverse la station](01-atelier-asynchrone.md) |
| Note 3 | consignes et grille : [`docs/notes/note-3.md`](../../docs/notes/note-3.md) |

La Revue piégée n°4 s'ouvre sur Moodle au moment voulu. Votre fiche d'Incident de Cycle vous est remise au tirage.

Vous tenez aussi `journal-s5.md`, à la racine du dépôt du binôme, comme les journaux des Séances précédentes : l'atelier dit où.

En binôme, dans le dépôt du binôme. En arrivant, conteneurs démarrés (`npm run up`, puis `npm run doctor`), récupérez les énoncés du jour depuis le dépôt du cours, sur le poste qui code ; la commande est la même sur les deux postes, qui ont chacun le remote `cours` depuis la Séance 3 :

<!-- parcours : deux postes -->
```bash
git pull --no-rebase --no-edit cours main
```

`--no-rebase --no-edit` fusionne les énoncés du jour avec vos commits, sans ouvrir d'éditeur : la commande marche que vous ayez commité depuis la dernière Séance ou non.

Les fichiers fournis sont dans [`fournitures/`](fournitures/) : `bourse/` pour le Service Bourse, `service-inventaire/` pour le nouveau service, tout entier. Comme en Séance 4, les tests fournis se terminent par `-test.ts` : la copie leur rend leur nom en `.test.ts`.

Trois terminaux servent toute la journée : le Service Bourse (`node service-bourse/src/main.ts`, port 3100), le Service Inventaire (`node service-inventaire/src/main.ts`, port 3200), et le vôtre. RabbitMQ a une interface d'administration : http://127.0.0.1:15672, `guest` et `guest`.

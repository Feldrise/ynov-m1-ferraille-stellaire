# Séance 3 : exposer le Service Bourse en API REST

Lundi 18 janvier 2027. Le déroulé de la journée est dans le support « Séance 3 », sur Moodle : c'est celui qui est projeté, et il renvoie vers chaque énoncé ci-dessous.

| Bloc | Énoncé |
|---|---|
| Atelier routes et validation | [Les routes de la Bourse, validées par Zod](01-atelier-routes-et-validation.md) |
| Gestion centralisée des erreurs | [Des refus que le Joueur comprend](02-erreurs-centralisees.md) |
| Documentation OpenAPI et atelier Familier n°3 | [Un contrat exact](03-openapi-et-familier-3.md) |
| Atelier authentification | [L'acheteur, c'est le Joueur du jeton](04-authentification.md) |

La Revue piégée n°2, le Ticket du Game Designer et le Boss n°2 s'ouvrent sur Moodle au moment voulu.

Aujourd'hui, tu travailles **en binôme**, et ce binôme reste le même jusqu'à la Note 3. Un seul dépôt par binôme : celui que vous choisissez au début du premier atelier. Vous y tenez aussi `journal-s3.md`, un par binôme, comme `journal-s1.md` et `journal-s2.md` : le premier atelier dit comment.

En arrivant, conteneurs démarrés : `npm run up`, puis `npm run doctor`.

Les fichiers fournis sont dans [`fournitures/`](fournitures/), un dossier par atelier. Chaque énoncé dit lesquels copier, et où. Les tests fournis se terminent par `-test.ts` pour que `npm test` ne les lance pas ici : la copie leur rend leur nom en `.test.ts`.

Pour lancer le Service Bourse : `node service-bourse/src/main.ts` (port 3100, contrat sur http://127.0.0.1:3100/docs). Pour repartir du jeu de démonstration : `node service-bourse/src/main.ts --reinitialiser`.

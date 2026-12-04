# Quel spectateur êtes-vous ?

Page en ligne : https://arthurchup.github.io/recommandations/

Trois curseurs pour se situer sur les trois grandes oppositions qui structurent les goûts de cinéma (cinéma indépendant ↔ blockbusters, niveau d'exigence, polars ↔ films familiaux), plus un curseur horreur ↔ romance. La page en déduit le profil de spectateur le plus proche parmi cinq profils, puis propose des films : les incontournables du profil et une sélection plus personnelle.

Projet Data Films (formation Data Analyst, Le Wagon), décembre 2026. Page autonome : toutes les données sont dans `index.html`, sans serveur.

## Méthode

- **Axes et profils** : 102 322 spectateurs de MovieLens 32M ayant noté au moins 20 films sortis de 2000 à 2025. Pour chacun, 42 affinités de goût (genres, langue, popularité, budget, durée, époque, saga, note IMDb, réalisatrice, premier rôle féminin, premier film) ; analyse en composantes principales (les trois premiers axes donnent les curseurs) ; cinq profils stables issus d'un clustering de consensus (15 k-means).
- **Position des films** (2 032 films) : moitié selon leurs propres caractéristiques (les mêmes 42 catégories, projetées sur les mêmes axes), moitié selon la position moyenne de leurs fans MovieLens.
- **Qualité** : moyenne des notes IMDb, SensCritique et AlloCiné spectateurs, réduite pour les films peu votés sur IMDb.
- **Classement** : proximité avec les curseurs + qualité, dont le poids dépend du curseur « niveau d'exigence ».
- **Test** : sur 1 022 spectateurs mis de côté (position calculée sur la moitié de leurs notes, vérification sur l'autre moitié), cette combinaison fait mieux que recommander simplement les films les mieux notés (+0,37 point contre +0,33 sur les 10 premiers films, en écart à la note habituelle du spectateur).

Le détail est dans la section « Méthode et arbitrages » de la page.

## Sources et conditions

- MovieLens 32M, GroupLens Research, université du Minnesota. F. M. Harper et J. A. Konstan, « The MovieLens Datasets: History and Context », *ACM Transactions on Interactive Intelligent Systems* 5(4), 2015, https://doi.org/10.1145/2827872. Usage non commercial ; aucune approbation de GroupLens ni de l'université du Minnesota.
- This product uses the TMDB API but is not endorsed or certified by TMDB.
- Information courtesy of IMDb (https://www.imdb.com). Used with permission.
- Notes SensCritique et AlloCiné, à titre indicatif.

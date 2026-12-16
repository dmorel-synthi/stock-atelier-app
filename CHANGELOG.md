# Historique des versions — application Stock atelier

## v1.12.0 — 16 décembre 2026

- Rôle **saisie + inventaire** : accès à l'écran Inventaire (comptages, articles à compter) sans les droits administrateur.

## v1.11.0 — 15 décembre 2026

- Écran **Réceptionner** : les réceptions déjà **validées dans Odoo** sont proposées (badge « Validée Odoo »)
  tant qu'elles n'ont pas été saisies dans l'application, quantités pré-remplies avec ce qui a été reçu dans Odoo.
- La **recherche** retrouve aussi les réceptions déjà saisies dans l'application (grisées, « déjà reçue le … par … ») ;
  elles s'ouvrent avec un avertissement de double comptage.

## v1.10.1 — 11 décembre 2026
- Admin : bandeau « Les emails ne partent pas » (accueil et réglages) avec le message d'erreur du serveur d'envoi et la marche à suivre.

## v1.10.0 — 10 décembre 2026
- Réceptions Odoo : présentation « Par commande (A…) » (par défaut, choix mémorisé) ou « Par WH/IN ». Une commande avec plusieurs WH/IN en attente ouvre la liste de ses réceptions ; la recherche accepte le n° de commande, le WH/IN ou le fournisseur.
- Écran de réception : n° de commande en titre quand on vient de la vue par commande.

## v1.9.0 — 10 décembre 2026
- Réceptionner : liste des réceptions Odoo WH/IN « Prêt » et « Partiel » (mise à jour chaque nuit), filtrable par n° WH/IN, fournisseur ou commande, en complément de la recherche d'article.
- Écran de réception d'un WH/IN : tous ses articles, quantités pré-remplies avec le reste à recevoir (converties dans l'unité du stock ; rouleaux en nombre), lignes à décocher si non livrées, validation en une fois avec WH/IN et fournisseur renseignés automatiquement.
- Lignes signalées : article absent du référentiel, conversion impossible (longueur ou laize manquante), déjà reçu ; WH/IN entièrement reçus masqués.

## v1.8.0 — 7 décembre 2026
- Inventaire : affichage de l'inventaire précédent (quantité, date, auteur, écart alors constaté) et de la variation depuis ce comptage ; la fiche indique la quantité du dernier comptage.
- Bouton « Demander un achat » sur la fiche (consultation du stock et consommation) : quantité suggérée pour revenir au confort (en rouleaux pour les matières en rouleau), Normal / Urgent, fournisseur souhaité, commande client, commentaire ; alerte si une demande récente existe déjà pour l'article.
- Historique : demandes d'achat visibles et filtrables.

## v1.6.0 — 5 décembre 2026
- Seuil mini et stock de confort affichés sur toutes les fiches et listes d'articles.
- Code couleur du stock : rouge (sous seuil mini + 20 %, ou négatif), orange (de mini + 20 % à 50 % du confort), vert (à partir de 50 % du confort) ; bornes affichées sur la fiche.
- Fiche article : jauge avec repères mini / confort et quantité manquante pour atteindre le confort.
- Saisie et réception : niveau du stock après l'opération ; liste du stock : nombre d'articles par couleur.

## v1.5.0 — 5 décembre 2026
- Plusieurs fournisseurs par article : recherche par la référence de n'importe quel fournisseur, liste des fournisseurs sur la fiche, repère « +n fourn. » dans les listes.
- Réception : choix obligatoire du fournisseur quand l'article en a plusieurs ; le fournisseur est enregistré sur la ligne et affiché dans l'historique et le panier.

## v1.4.1 — 5 décembre 2026
- Connexion : message d'erreur précis au lieu de « data.json introuvable » (dépôt mal orthographié ou jeton sans accès, branche inexistante, dépôt de l'application saisi à la place du dépôt des données, calcul jamais lancé), affiché sur l'écran de mise en service.

## v1.4.0 — 5 décembre 2026
- Vue du stock par catégorie : bouton « Catégories », choix d'une ou plusieurs catégories (niveaux parents inclus), mémorisé sur l'appareil.
- Liste du stock regroupée par catégorie, avec nombre d'articles et m² par groupe.
- Bandeau de synthèse de la sélection : articles, m² disponibles, sous le seuil, en négatif, à compter.
- Fiche article : affichage de la catégorie.
- Le niveau commun à toutes les catégories (ex. « Biens » dans Odoo) est masqué : « Biens / HA - PVC » s'affiche « HA - PVC ».

## v1.3.0 — 5 décembre 2026
- Repère « à compter » sur les articles jamais comptés (ni inventaire, ni stock initial dans le référentiel).
- Filtre « À compter » dans la liste du stock : les articles déjà utilisés sont en tête.
- Fiche article : « Stock jamais vérifié » et bouton « Compter maintenant » (admin), ou date du dernier comptage.
- Accueil (admin) : nombre d'articles utilisés à compter ; le bouton Inventaire ouvre directement cette liste.

## v1.2.0 — 3 décembre 2026
- Surface disponible en m² : fiche article, liste du stock (avec total), saisie et inventaire.

## v1.1.0 — 3 décembre 2026
- Un code scanné égal à la référence interne (ex. HA.310) ouvre l'article.
- Réception : libellé « rouleaux (ou barres) » avec la longueur unitaire.

## v1.0.0 — 3 décembre 2026
- Première version : consommation / rebut, réception, panier, stock, historique, annulation, inventaire, scan caméra, mode démo.

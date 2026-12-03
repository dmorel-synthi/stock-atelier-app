# Stock atelier Sinthylène — application

Application web installable (PWA) : un fichier `index.html` autonome, plus son manifeste, son service worker et ses icônes.
Elle ne contient **aucune donnée ni aucun jeton** : elle peut être hébergée dans un dépôt public (GitHub Pages).

- Mode démonstration intégré : données fictives, rien n'est envoyé.
- Mode GitHub : lit `sorties/data.json` et écrit chaque saisie dans `journal/` du dépôt privé `sinthylene-stock`
  avec un jeton fine-grained saisi sur l'appareil (*Contents : Read and write*, limité à ce seul dépôt).
- Scan caméra : bibliothèque html5-qrcode chargée depuis cdn.jsdelivr.net au premier scan (connexion internet requise).
  La caméra exige une adresse en https, ce que GitHub Pages fournit.

Installation et fonctionnement : voir le README du dépôt `sinthylene-stock`.

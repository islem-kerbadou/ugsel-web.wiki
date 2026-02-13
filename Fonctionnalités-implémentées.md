# API

- **1. Gestion des Types de Sports (SportType) :** Permet de définir des catégories de sports (ex: Collectif / Individuel).
  - *Champs gérés :* `code` (Identifiant unique du type, ex: 'CO') et `label` (Libellé descriptif optionnel).

- **2. Gestion des Sports (Sport) :** Permet de gérer la liste des disciplines sportives.
  - *Champs gérés :* `name` (Nom du sport) et `sportType` (Relation vers un ou plusieurs Types de Sports).

- **3. Gestion des Compétitions (Competition) :** Permet de créer des compétitions spécifiques rattachées à un sport.
  - *Champs gérés :* `name` (Nom de la compétition) et `sport` (Relation *Many-to-One* vers le Sport concerné).

- **4. Gestion des Championnats (Championship) :** Niveau le plus fin, permet d'organiser un championnat au sein d'une compétition.
  - *Champs gérés :* `name` (Nom du championnat) et `competition` (Relation *Many-to-One* vers la Compétition parente).
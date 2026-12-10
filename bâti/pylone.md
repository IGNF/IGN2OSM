# Pylône

<https://bdtopoexplorer.ign.fr/pylone>

Les objets de la classe BDTopo `Pylône` sont convertis en noeuds avec `power` = `tower`.

## Géométrie

Type de géométrie : Point 3D

à convertir en noeud OSM

## Attributs

### Cleabs

Pas d'équivalent OSM.

Envisageable de créer une clef `ref:FR:BDTopo` pour le conserver.

### Etat de l'objet bati

TODO

Valeurs possibles : En construction | En projet | En ruine | En service

### Numéro

Correspond au tag `ref`.

### Date de création

Pas d'équivalent OSM (correspond plutôt à une métadonnée).

### Date de modification

Pas d'équivalent OSM (correspond plutôt à une métadonnée).

### Date d'apparition

Correspond au tag `start_date`.

### Date de confirmation

Correspond au tag `check_date`.

### Sources

Correspond au tag `source`.

### Identifiants sources

Pas d'équivalent OSM.

Envisageable de créer une clef `ref:FR:*` pour le conserver.

### Méthode d'acquisition planimétrique

Pas d'équivalent OSM.

### Précision planimétrique

Pas d'équivalent OSM.

### Méthode d'acquisition altimétrique

Pas d'équivalent OSM.

### Précision altimétrique

Pas d'équivalent OSM.

### Hauteur

Correspond au tag `height`.

Cas particulier : si `Hauteur` = `0` peut être ignoré.

TODO vérifier si arrondi nécessaire.

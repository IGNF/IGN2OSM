# Réservoir

<https://bdtopoexplorer.ign.fr/reservoir>

Les objets de la classe BDTopo `Réservoir` sont convertis en zones avec `man_made` = `*`. L'attribut Nature permet de définir le tag exact à utiliser.

## Géométrie

Type de géométrie : MultiPolygone 3D

à convertir en zone OSM (chemin fermé ou relation multipolygone)

## Attributs

### Cleabs

Pas d'équivalent OSM.

Envisageable de créer une clef `ref:FR:BDTopo` pour le conserver.

### Nature

TODO à vérifier

- `Nature` = `Château d'eau` correspond à `man_made` = `water_tower`.
- `Nature` = `Réservoir d'eau ou château d'eau au sol` correspond à `man_made` = `reservoir_covered`.
- `Nature` = `Réservoir industriel` ou `Inconnue` correspond à `man_made` = `storage_tank`.

### Etat de l'objet bati

TODO

Valeurs possibles : En construction | En projet | En ruine | En service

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

### Altitude minimale sol

Pas d'équivalent OSM.

### Altitude minimale toit

Pas d'équivalent OSM.

### Hauteur

Correspond au tag `height`.

Cas particulier : si `Hauteur` = `0` peut être ignoré.

TODO vérifier si arrondi nécessaire.

### Altitude maximale sol

Pas d'équivalent OSM.

### Altitude maximale toit

Pas d'équivalent OSM.

### Origine du bâtiment

Pas d'équivalent OSM.

### Volume

Correspond au tag `capacity`.

TODO vérifier si arrondi nécessaire, ou valeurs vides

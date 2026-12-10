# Construction surfacique

<https://bdtopoexplorer.ign.fr/construction_surfacique>

Les objets de la classe BDTopo `Construction surfacique` sont convertis en TODO.

## Géométrie

Type de géométrie : MultiPolygone 3D

à convertir en zone OSM (chemin fermé ou relation multipolygone)

## Attributs

### Cleabs

Pas d'équivalent OSM.

Envisageable de créer une clef `ref:FR:BDTopo` pour le conserver.

### Nature

 TODO Autres valeurs possibles : Cale | Dalle

- `Nature` = `Barrage` correspond à `waterway` = `dam`. TODO aussi présent dans construction_lineaire
- `Nature` = `Ecluse` correspond à `waterway` = `lock_gate`. TODO à vérifier (c'est l'objet ponctuel de porte de l'écluse, donc ne correspond pas)
- `Nature` = `Pont` correspond à `man_made` = `bridge`. TODO aussi présent dans construction_lineaire
- `Nature` = `Escalier` correspond à `highway` = `steps` + `area` = `yes`. TODO à vérifier

### Nature détaillée

TODO Valeurs possibles : Sans valeur | Ascenseur à bateaux | Dalle de protection | Dalle urbaine | Pont mobile | Pont-canal | Viaduc

- `Nature détaillée` = `Viaduc` correspond à `bridge:structure` = `viaduct`. TODO aussi présent dans construction_lineaire

### Toponyme

Correspond au tag `name`.

TODO vérifier la pertinence d'un tag name pour ces objets

### Statut du toponyme

Pas d'équivalent OSM.

### Importance

Pas d'équivalent OSM.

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

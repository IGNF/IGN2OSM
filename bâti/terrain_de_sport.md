# Terrain de sport

<https://bdtopoexplorer.ign.fr/terrain_de_sport>

Les objets de la classe BDTopo `Terrain de sport` sont convertis en zones avec `leisure` = `*`. L'attribut Nature permet de définir le tag exact à utiliser.

## Géométrie

Type de géométrie : MultiPolygone 3D

à convertir en zone OSM (chemin fermé ou relation multipolygone)

## Attributs

### Cleabs

Pas d'équivalent OSM.

Envisageable de créer une clef `ref:FR:BDTopo` pour le conserver.

### Nature et Nature détaillée

TODO à vérifier

- `Nature` = `Bassin de natation` correspond à `leisure` = `swimming_pool` + `sport` = `swimming`.
- `Nature` = `Carrière équestre` correspond à `leisure` = `pitch` + `sport` = `equestrian`.
- `Nature` = `Grand terrain de sport` + `Nature détaillée` = `Terrain de football` correspond à `leisure` = `pitch` + `sport` = `soccer`.
- `Nature` = `Grand terrain de sport` + `Nature détaillée` = `Terrain de polo` correspond à `leisure` = `pitch` +`sport` = `equestrian` TODO ?
- `Nature` = `Grand terrain de sport` + `Nature détaillée` = `Terrain de rugby` correspond à `leisure` = `pitch` + `sport` = `rugby_union`. TODO à vérifier côté IGN
- `Nature` = `Grand terrain de sport` + `Nature détaillée` sans valeur correspond à `leisure` = `pitch`.
- `Nature` = `Petit terrain multi-sports` + `Nature détaillée` = `City-stade` ou sans valeur correspond à `leisure` = `pitch` + `sport` = `multi`.
- `Nature` = `Petit terrain multi-sports` + `Nature détaillée` = `Terrain de basket-ball` correspond à `leisure` = `pitch` + `sport` = `basketball`.
- `Nature` = `Petit terrain multi-sports` + `Nature détaillée` = `Terrain de handball` correspond à `leisure` = `pitch` + `sport` = `handball`.
- `Nature` = `Petit terrain multi-sports` + `Nature détaillée` = `Terrain de pelote basque` correspond à `leisure` = `pitch` + `sport` = `pelota`.
- `Nature` = `Petit terrain multi-sports` + `Nature détaillée` = `Terrain de volley-ball` correspond à `leisure` = `pitch` + `sport` = `volleyball`.
- `Nature` = `Piste de sport` + `Nature détaillée` = `Piste d'hippodrome` correspond à `leisure` = `track` + `sport` = `horse_racing`.
- `Nature` = `Piste de sport` + `Nature détaillée` = `Piste de cynodrome` correspond à `leisure` = `track` + `sport` = `dog_racing`.
- `Nature` = `Piste de sport` + `Nature détaillée` = `Piste de sports mécaniques` correspond à `leisure` = `track` + `sport` = `motor`.
- `Nature` = `Piste de sport` + `Nature détaillée` = `Piste de vélodrome` correspond à `leisure` = `track` + `sport` = `cycling`.
- `Nature` = `Piste de sport` + `Nature détaillée` = `Stade d'athlétisme` correspond à `leisure` = `track` + `sport` = `athletics`.
- `Nature` = `Piste de sport` + `Nature détaillée` sans valeur correspond à `leisure` = `track`.
- `Nature` = `Terrain de tennis` + `Nature détaillée` sans valeur correspond à `leisure` = `pitch` + `sport` = `tennis`.
- `Nature` = `Terrain de tennis` + `Nature détaillée` = `Terrain de padel` à `leisure` = `pitch` + `sport` = `padel`.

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

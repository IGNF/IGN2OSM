# Bâtiment

<https://bdtopoexplorer.ign.fr/batiment>

Les objets de la classe BDTopo `Bâtiment` sont convertis en zone (chemin fermé ou relation multipolygone) avec le tag `building` = `*`. Les attributs `Nature` ainsi que `Construction lègère` et `Usage 1` permettent de déterminer la valeur de la clef.

## Géométrie

Type de géométrie : MultiPolygone 3D

à convertir en zone OSM (chemin fermé ou relation multipolygone)

## Attributs

### Cleabs

Pas d'équivalent OSM.

Envisageable de créer une clef `ref:FR:BDTopo` pour le conserver.

### Nature

- `Nature` = `Arc de triomphe` ou `Monument` correspond à `building` = `yes` + `historic` = `monument`.
- `Nature` = `Arène ou théâtre antique` correspond à `building` = `yes` + `historic` = `amphitheatre`.
- `Nature` = `Chapelle` correspond à `building` = `chapel`.
- `Nature` = `Château` correspond à `building` = `castle`. TODO historic = castle + redondace avec zone_d_habitation
- `Nature` = `Eglise` correspond à `building` = `church`.
- `Nature` = `Fort, blockhaus, casemate` correspond à `building` = `bunker`.
- `Nature` = `Moulin à vent` correspond à `building` = `yes` + `man_made` = `windmill`.
- `Nature` = `Serre` correspond à `building` = `greenhouse`.
- `Nature` = `Silo` correspond à `building` = `silo`.
- `Nature` = `Tour, donjon` correspond à `building` = `tower`.
- `Nature` = `Tribune` correspond à `building` = `grandstand`.
- `Nature` = `Indifférenciée` ou `Industriel, agricole ou commercial` correspond à `building` = `yes`.

Remarque : Construction légère ou d'autres attributs peuvent venir surcharger cette valeur TODO

### Usage 1

TODO possible de faire building = commercial / industrial / farm_auxiliary / etc mais vérifier si pertinent par rapport à building=yes

### Usage 2

Pas d'équivalent OSM.

### Construction légère

Utilisé uniquement si `Usage 1` = `Annexe`

building=shed TODO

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

### Nombre de logements

Correspond au tag `building:flats`.

### Nombre d'étages

Correspond au tag `building:levels`.

### Matériaux des murs

TODO à vérifier

- `Matériaux des murs` = `1` ou `01` ou `10` ou `11` ou `12` ou `13` ou `14` ou `15` ou `16` ou `19` correspond à `building:material` = `stone`.
- `Matériaux des murs` = `2` ou `02` ou `20` ou `21` ou `22` ou `23` ou `24` ou `25` ou `26` ou `29` correspond également à `building:material` = `stone`.
- `Matériaux des murs` = `3` ou `03` ou `30` ou `33` ou `32` ou `33` ou `34` ou `35` ou `36` ou `39` correspond à `building:material` = `concrete`.
- `Matériaux des murs` = `4` ou `04` ou `40` ou `44` ou `42` ou `44` ou `44` ou `45` ou `46` ou `49` correspond à `building:material` = `brick`.
- `Matériaux des murs` = `5` ou `05` ou `50` ou `55` ou `52` ou `55` ou `55` ou `55` ou `56` ou `59` correspond à `building:material` = `cement_block`.
- `Matériaux des murs` = `6` ou `06` ou `60` ou `66` ou `62` ou `66` ou `66` ou `65` ou `66` ou `69` correspond à `building:material` = `wood`.

### Matériaux de la toiture

TODO à vérifier

- `Matériaux de la toiture` = `1` ou `01` ou `10` ou `11` ou `12` ou `13` ou `14` ou `19` correspond à `roof:material` = `roof_tiles`.
- `Matériaux de la toiture` = `2` ou `02` ou `20` ou `21` ou `22` ou `23` ou `24` ou `29` correspond à `roof:material` = `slate`.
- `Matériaux de la toiture` = `3` ou `03` ou `30` ou `31` ou `32` ou `33` ou `34` ou `39` ou `TL` correspond à `roof:material` = `metal`.
- `Matériaux de la toiture` = `4` ou `04` ou `40` ou `41` ou `42` ou `43` ou `44` ou `49` correspond à `roof:material` = `concrete`.

### Hauteur

Correspond au tag `height`.

Cas particulier : si `Hauteur` = `0` peut être ignoré.

TODO vérifier si arrondi nécessaire.

### Altitude minimale sol

Pas d'équivalent OSM.

### Altitude minimale toit

Pas d'équivalent OSM.

### Altitude maximale toit

Pas d'équivalent OSM.

### Altitude maximale sol

Pas d'équivalent OSM.

### Origine du bâtiment

Le tag `source:geometry` peut être utilisé pour conserver cet attribut :

- `Origine du bâtiment` = `Cadastre` correspond à `source:geometry` = `cadastre`.
- `Origine du bâtiment` = `Imagerie aérienne` correspond à `source:geometry` = `BD Ortho IGN`.
- `Origine du bâtiment` = `Lidar HD` correspond à `source:geometry` = `Lidar IGN`.
- `Origine du bâtiment` = `Autre` peut être ignoré

### Appariement fichiers fonciers

Pas d'équivalent OSM.

### Identifiants RNB

Correspond au tag `ref:FR:RNB`. TODO valeurs multiples possibles

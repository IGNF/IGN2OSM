# Construction ponctuelle

<https://bdtopoexplorer.ign.fr/construction_ponctuelle>

Les objets de la classe BDTopo `Construction ponctuelle` sont convertis en TODO.

## Géométrie

Type de géométrie : Point 3D

à convertir en noeud OSM

## Attributs

### Cleabs

Pas d'équivalent OSM.

Envisageable de créer une clef `ref:FR:BDTopo` pour le conserver.

### Nature

- `Nature` = `Antenne` correspond à `man_made` = `mast` + `tower:type` = `communication`.
- `Nature` = `Autre construction élevée` correspond à `man_made` = `mast`. TODO peut-être à écarter car trop flou ?
- `Nature` = `Calvaire` correspond à `historic` = `wayside_cross` + `wayside_cross` = `calvary`.
- `Nature` = `Cheminée` correspond à `man_made` = `chimney`.
- `Nature` = `Clocher` correspond à `man_made` = `tower` + `tower:type` = `bell_tower`.
- `Nature` = `Croix` correspond à `historic` = `wayside_cross`.
- `Nature` = `Eolienne` correspond à `power` = `generator` + `generator:source` = `wind` + `generator:method` = `wind_turbine`.
- `Nature` = `Minaret` correspond à `man_made` = `tower` + `tower:type` = `minaret`.
- `Nature` = `Transformateur` correspond à `power` = `transformer`.

TODO autres valeurs possibles : Phare | Puits d'hydrocarbures | Torchère

### Nature détaillée

TODO Valeurs possibles : Sans valeur | Antenne-relais | Campanile | Chevalement | Mât d'éclairage | Mât de mesure | Oratoire | Puits de gaz | Puits de pétrole | Pylône de pont | Pylône météo | Radôme | Statue | Structure artificielle d'escalade | Tour de guet | Tour hertzienne | Vierge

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

### Hauteur

Correspond au tag `height`.

Cas particulier : si `Hauteur` = `0` peut être ignoré.

TODO vérifier si arrondi nécessaire.
TODO à ignorer pour les éoliennes car c'est la hauteur totale et pas la hauteur du mât ?

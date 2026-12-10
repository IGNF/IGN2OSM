# Construction linéaire

<https://bdtopoexplorer.ign.fr/construction_lineaire>

Les objets de la classe BDTopo `BConstruction linéaire` sont convertis en TODO.
Les attributs `Nature` et `Nature détaillée` permettent de définir le tag principal approprié.

## Géométrie

Type de géométrie : Ligne 3D

à convertir en TODO

## Attributs

### Cleabs

Pas d'équivalent OSM.

Envisageable de créer une clef `ref:FR:BDTopo` pour le conserver.

### Nature

- `Nature` = `Barrage` correspond à `waterway` = `dam`. TODO aussi présent dans construction_surfacique
- `Nature` = `Clôture` correspond à `barrier` = `fence`.
- `Nature` = `Fronton de pelote basque` correspond à `leisure` = `pitch` + `sport` = `pelota`.
- `Nature` = `Mur` correspond à `barrier` = `wall`.
- `Nature` = `Mur anti-bruit` correspond à `barrier` = `wall` + `wall` = `noise_barrier`.
- `Nature` = `Mur de soutènement` correspond à `barrier` = `retaining_wall`.
- `Nature` = `Pont` correspond à `man_made` = `bridge`. TODO aussi présent dans construction_surfacique
- `Nature` = `Quai` correspond à `man_made` = `quay`. TODO à vérifier
- `Nature` = `Ruines` correspond à `historic` = `ruins`. TODO à vérifier
- `Nature` = `Tunnel` correspond à `man_made` = `tunnel`.

TODO autre valeurs possibles : Autre ligne descriptive | Portique portuaire | Sport de montagne

### Nature détaillée

- `Nature détaillée` = `Viaduc` correspond à `bridge:structure` = `viaduct`. TODO aussi présent dans construction_surfacique

TODO autre valeurs possibles : Sans valeur | Aqueduc | Brise-lames | Cale | Cale réservée aux secours | Culture en terrasse | Digue | Débarcadère | Epi | Grue portuaire | Jetée | Jetée de dérivation | Mur de pierres sèches | Paravalanche | Passerelle | Piste de bobsleigh | Piste de luge | Pont isolé | Pont mobile | Pont submersible | Pont tournant | Pont transbordeur | Ponton | Pêche au carrelet | Pêcherie | Rempart | Seuil | Tranchée | Tremplin de ski | Vanne | Voie ferrée déposée

### Toponyme

Correspond au tag `name`.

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

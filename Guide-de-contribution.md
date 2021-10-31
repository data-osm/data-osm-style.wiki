> Exemple des châteaux

### Page OSM
Ouvrir la page des châteaux : https://wiki.openstreetmap.org/wiki/Tag:historic%3Dcastle

### taginfo
Aller sur taginfo, pour le tag considéré : https://taginfo.openstreetmap.fr/tags/historic=castle

Voir les combinaisons les plus fréquentes. Par exemple, https://taginfo.openstreetmap.fr/keys/castle_type#values

Lister les tags à utiliser

### Requête Admin OSM
Aller dans admin OSM, créer la requête historic='castle'
Télécharger la donnée sous data/castle.gpkg


### QGIS

Ouvrir le projet QGIS A-E.qgs

Ajouter la donnée castle.gpkg

### svgrepo
Ouvrir svgrepo.com et chercher les icônes relatifs aux valeurs des tags à utiliser

Les télécharger localement, dans le dossier svgs

### Styles et seuils de zoom
Créer un style ensemble de règles avec les groupes : zoom fort, zoom moyen, zoom faible

Dans zoom fort, affiner avec un ensemble de catégories. Par exemple, pour le type de château, classer selon hstore_to_json['castle_type']

Ajouter l'icône svg correspondant à chaque catégorie

Pour zoom moyen, zoom faible, créer des styles plus simples. On peut verrouiller un élément de style pour que la couleur n'affecte que le haut du château.

On affecte les seuils de zoom à chaque groupe zoom fort, zoom moyen et zoom faible. On peut utiliser le curseur pour choisir le seuil de zoom correspondant à la fenêtre carte courante. On arrondit les valeurs. Par exemple, 248788 devient 250000

### Push
Pousser les modifs vers le repo

### Enregistrement du QML
On enregistre le style qml localement dans qml\castle.qml

Remplacer dans le qml les chemins locaux par les chemins vers github. Par exemple, C:\Users\mathieu\Desktop\datagistips\data-osm-style\svgs\castle\castle.csvg devient https://raw.githubusercontent.com/data-osm/data-osm-style/main/svgs/castle/castle.svg

### Ajout de la feuille de style
Aller dans admin OSM et affecter castle.qml à la couche.

### Contrôle
Vérifier sur le front end https://demo.openstreetmap.fr/map l'affichage de la couche château

Prendre des copies d'écran de l'interface et mémoriser certaines URLs avec affichage sympa dans cartes

### Dernier push
Comme le QML a été modifié, repousser les modifs sur le repo

### Communication
Tweeter la nouvelle couche, en mettant un lien centré sur France métropolitaine et comportant la couche Château

Voir par exemple ce tweet https://demo.openstreetmap.fr/map?layers=couche,733,10&pos=1.9009,46.7130,6

### Documentation
On peut documenter le style Château en créant une page [Château](https://github.com/data-osm/data-osm-style/wiki/Ch%C3%A2teaux) dans le wiki. 
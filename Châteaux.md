Pour Halloween

## Requête
    historic='castle'

https://overpass-turbo.eu/s/1cwP

## Taginfo
https://taginfo.openstreetmap.fr/keys/castle_type#values  
https://taginfo.openstreetmap.fr/tags/historic=castle

## Classif
castle_type, ruins, historic='castle'

## Icônes
https://www.svgrepo.com/vectors/castle/

## Page OSM
https://wiki.openstreetmap.org/wiki/Tag:historic%3Dcastle

## Emplacement
    Tourisme > Patrimoine > Châteaux

### Symbologie
#### Fantômes
```
with_variable(
'svg',
case
when osm_id % 2 then 'ghost1.svg'
when osm_id % 3 then 'ghost2.svg'
when osm_id % 5 then 'ghost3.svg'
end,
format('https://raw.githubusercontent.com/data-osm/data-osm-style/main/svgs/castle/%1', @svg)
)
```

### Exemples de rendus
ruins :  
https://demo.openstreetmap.fr/map?layers=couche,733,10&pos=2.8601,42.8817,13

ruins & defensive :  
https://demo.openstreetmap.fr/map?layers=couche,733,10&pos=2.8601,42.8817,13
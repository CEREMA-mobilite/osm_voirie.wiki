# Voirie

http://wiki.openstreetmap.org/wiki/OSM_tags_for_routing

http://wiki.openstreetmap.org/wiki/Map_Features#Highway


Dans OpenStreetMap, la voirie est représentée par le tag « highway ».
Tous le types de routes sont regroupés sous « highway = xxx », que ce soit les axes principaux (autoroutes, nationales…) ou bien les chemins annexes ou routes de campagne. Les zones piétonnes et zones cyclables sont aussi taggées en partie sous « highway ». 

Le large éventail de structure regroupées sous le tag « highway » (routes, zones piétonnes, pistes cyclables, signalisation, certains aménagements, etc) implique de sélectionner les données pertinentes suivant l’utilisation. C’est ce que nous verrons dans la partie suivante.


# Vélo

http://wiki.openstreetmap.org/wiki/Bicycle 

Traduction française : http://wiki.openstreetmap.org/wiki/FR:Bicycle

fait partie de : http://wiki.openstreetmap.org/wiki/Category:Bicycles

http://openstreetmap.fr/carte-apicy

http://www.apicy.fr/carte/realiser-une-carte-similaire

http://monomanie.free.fr/Carte/exemples/apicy21.mrules

http://carte.apicy.fr/


Pour obtenir les zones et pistes cyclables dans OpenStreetMap, il faut utiliser plusieurs tags.
En effet, les tags principaux pour les voies cyclables sont « highway=cycleway » et « cycleway=xxx ». 
Ces deux tags englobent la plupart des cas généraux. Cependant, pour obtenir une carte avec des informations détaillées sur les voies cyclables, il est nécessaires d’utiliser d’autres tags plus précis, tels que « oneway=yes » qui indique une voie à sens unique.


# Piétons

http://wiki.openstreetmap.org/wiki/Pedestrian  

Comme pour les zones cyclables, les zones piétonnes sont référencées sous le tag « highway ».
Ici, pas besoin de tags plus précis, une série de values simples sous « highway » permet de définir clairement les zones piétonnes.


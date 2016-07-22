_Tutoriel basé sur un système d’exploitation Ubuntu 16.04 LTS_  
_pré-requis : connaitre le contenu de la base OSM + installer (postgresql avec le schéma OSM + osmosis)_  
_faire un résumé des étapes avec un lien interne dans la page vers chaque paragraphe_  
_exemple [1) Extraire les données](#i-extraire-les-données)_  


## **I. Extraire les données**

Pour extraire les données depuis la BD OSM, plusieurs possibilités : 

- Pour les petites surfaces (villes) : 
Se rendre sur OpenStreetMap.org, dans "Exporter" puis :
	- Sélectionner manuellement les coordonnées N,S,W,E
	- Définir une zone (carré) à exporter
Cliquer ensuite sur "exporter". Une fenêtre de sauvegarde apparait. Le téléchargement peut démarrer.

Si un problème survient, c'est très probablement que la zone est trop grande. Dans ce cas, se reporter aux autres méthodes.

- Pour les surfaces plus importantes :
Se rendre sur "http://download.geofabrik.de/" puis sélectionner la zone voulue. La base de données est téléchargeable au format .pbf ou .bz2 la plupart du temps, quelques fois en .shp .



## **II. Importer les données dans PostgreSQL**

Une fois les données (fichier .pbf ou .osm) téléchargées, il faut les importer dans PostgreSQL via Osmosis, en utilisant ce script : 

> _osmosis --read-pbf file="SOURCE_DU_FICHIER.PBF" --write-pgsql host="VOTRE_ID_HOST" database="NOM_BASE_DE_DONNEES" user="NOM_UTILISATEUR" password="MOT_DE_PASSE"_

> _#ADD PGSNAPSHOT_SCHEMA :_
> _>>_

> _psql -d pgsnapshot -f /usr/share/doc/osmosis/examples/pgsnapshot_schema_0.6.sql_

> _#Or :_
> _>>_

> _-- Database creation script for the snapshot PostgreSQL schema._

> _-- Drop all tables if they exist._
> _DROP TABLE IF EXISTS actions;_
> _DROP TABLE IF EXISTS users;_
> _DROP TABLE IF EXISTS nodes;_
> _DROP TABLE IF EXISTS ways;_
> _DROP TABLE IF EXISTS way_nodes;_
> _DROP TABLE IF EXISTS relations;_
> _DROP TABLE IF EXISTS relation_members;_
> _DROP TABLE IF EXISTS schema_info;_

> _-- Drop all stored procedures if they exist._
> _DROP FUNCTION IF EXISTS osmosisUpdate();_


> _-- Create a table which will contain a single row defining the current schema version._
> _CREATE TABLE schema_info (_
>     _version integer NOT NULL_
> _);_


> _-- Create a table for users._
> _CREATE TABLE users (_
>     _id int NOT NULL,_
>     _name text NOT NULL_
> _);_


> _-- Create a table for nodes._
> _CREATE TABLE nodes (_
>     _id bigint NOT NULL,_
>     _version int NOT NULL,_
>     _user_id int NOT NULL,_
>     _tstamp timestamp without time zone NOT NULL,_
>     _changeset_id bigint NOT NULL,_
>     _tags hstore_
> _);_
> _-- Add a postgis point column holding the location of the node._
> _SELECT AddGeometryColumn('nodes', 'geom', 4326, 'POINT', 2);_


> _-- Create a table for ways._
> _CREATE TABLE ways (_
>     _id bigint NOT NULL,_
>     _version int NOT NULL,_
>     _user_id int NOT NULL,_
>     _tstamp timestamp without time zone NOT NULL,_
>     _changeset_id bigint NOT NULL,_
>     _tags hstore,_
>     _nodes bigint[]_
> _);_


> _-- Create a table for representing way to node relationships._
> _CREATE TABLE way_nodes (_
>     _way_id bigint NOT NULL,_
>     _node_id bigint NOT NULL,_
>     _sequence_id int NOT NULL_
> _);_


> _-- Create a table for relations._
> _CREATE TABLE relations (_
>     _id bigint NOT NULL,_
>     _version int NOT NULL,_
>     _user_id int NOT NULL,_
>     _tstamp timestamp without time zone NOT NULL,_
>     _changeset_id bigint NOT NULL,_
>     _tags hstore_
> _);_

> _-- Create a table for representing relation member relationships._
> _CREATE TABLE relation_members (_
>     _relation_id bigint NOT NULL,_
>     _member_id bigint NOT NULL,_
>     _member_type character(1) NOT NULL,_
>     _member_role text NOT NULL,_
>     _sequence_id int NOT NULL_
> _);_


> _-- Configure the schema version._
> _INSERT INTO schema_info (version) VALUES (6);_


> _-- Add primary keys to tables._
> _ALTER TABLE ONLY schema_info ADD CONSTRAINT pk_schema_info PRIMARY KEY (version);_

> _ALTER TABLE ONLY users ADD CONSTRAINT pk_users PRIMARY KEY (id);_

> _ALTER TABLE ONLY nodes ADD CONSTRAINT pk_nodes PRIMARY KEY (id);_

> _ALTER TABLE ONLY ways ADD CONSTRAINT pk_ways PRIMARY KEY (id);_

> _ALTER TABLE ONLY way_nodes ADD CONSTRAINT pk_way_nodes PRIMARY KEY (way_id, sequence_id);_

> _ALTER TABLE ONLY relations ADD CONSTRAINT pk_relations PRIMARY KEY (id);_

> _ALTER TABLE ONLY relation_members ADD CONSTRAINT pk_relation_members PRIMARY KEY (relation_id, sequence_id);_


> _-- Add indexes to tables._
> _CREATE INDEX idx_nodes_geom ON nodes USING gist (geom);_

> _CREATE INDEX idx_way_nodes_node_id ON way_nodes USING btree (node_id);_

> _CREATE INDEX idx_relation_members_member_id_and_type ON relation_members USING btree (member_id, member_type);_


> _-- Set to cluster nodes by geographical location._
> _ALTER TABLE ONLY nodes CLUSTER ON idx_nodes_geom;_

> _-- Set to cluster the tables showing relationship by parent ID and sequence_
> _ALTER TABLE ONLY way_nodes CLUSTER ON pk_way_nodes;_
> _ALTER TABLE ONLY relation_members CLUSTER ON pk_relation_members;_

> _-- There are no sensible CLUSTER orders for users or relations._
> _-- Depending on geometry columns different clustings of ways may be desired._

> _-- Create the function that provides "unnest" functionality while remaining compatible with 8.3._
> _CREATE OR REPLACE FUNCTION unnest_bbox_way_nodes() RETURNS void AS $$_
> _DECLARE_
> 	_previousId ways.id%TYPE;_
> 	_currentId ways.id%TYPE;_
> 	_result bigint[];_
> 	_wayNodeRow way_nodes%ROWTYPE;_
> 	_wayNodes ways.nodes%TYPE;_
> _BEGIN_
> 	_FOR wayNodes IN SELECT bw.nodes FROM bbox_ways bw LOOP_
> 		_FOR i IN 1 .. array_upper(wayNodes, 1) LOOP_
> 			_INSERT INTO bbox_way_nodes (id) VALUES (wayNodes[i]);_
> 		_END LOOP;_
> 	_END LOOP;_
> _END;_
> _$$ LANGUAGE plpgsql;_


> _-- Create customisable hook function that is called within the replication update transaction._
> _CREATE FUNCTION osmosisUpdate() RETURNS void AS $$_
> _DECLARE_
> _BEGIN_
> _END;_
> _$$ LANGUAGE plpgsql;_

> _-- Manually set statistics for the way_nodes and relation_members table_
> _-- Postgres gets horrible counts of distinct values by sampling random pages_
> _-- and can be off by an 1-2 orders of magnitude_

> _-- Size of the ways table / size of the way_nodes table_
> _ALTER TABLE way_nodes ALTER COLUMN way_id SET (n_distinct = -0.08);_

> _-- Size of the nodes table / size of the way_nodes table * 0.998_
> _-- 0.998 is a factor for nodes not in ways_
> _ALTER TABLE way_nodes ALTER COLUMN node_id SET (n_distinct = -0.83);_

> _-- API allows a maximum of 2000 nodes/way. Unlikely to impact query plans._
> _ALTER TABLE way_nodes ALTER COLUMN sequence_id SET (n_distinct = 2000);_

> _-- Size of the relations table / size of the relation_members table_
> _ALTER TABLE relation_members ALTER COLUMN relation_id SET (n_distinct = -0.09);_

> _-- Based on June 2013 data_
> _ALTER TABLE relation_members ALTER COLUMN member_id SET (n_distinct = -0.62);_

> _-- Based on June 2013 data. Unlikely to impact query plans._
> _ALTER TABLE relation_members ALTER COLUMN member_role SET (n_distinct = 6500);_

> _-- Based on June 2013 data. Unlikely to impact query plans._
> _ALTER TABLE relation_members ALTER COLUMN sequence_id SET (n_distinct = 10000);_


> _#ADD PGSNAPSHOT_SCHEMA LINESTRING : _
> _>>_

> _psql -d pgsnapshot -f /usr/share/doc/osmosis/examples/pgsnapshot_schema_0.6_linestring.sql_

> _#Or :_
> _>>_

> _-- Add a postgis GEOMETRY column to the way table for the purpose of storing the full linestring of the way._
> _SELECT AddGeometryColumn('ways', 'linestring', 4326, 'GEOMETRY', 2);_

> _-- Add an index to the bbox column._
> _CREATE INDEX idx_ways_linestring ON ways USING gist (linestring);_

> _-- Cluster table by geographical location._
> _CLUSTER ways USING idx_ways_linestring;_


La base est ensuite disponible dans PostgreSQL. 



## **III. Requête SQL sur les tags Voirie/Vélo/Marche**

L’étape suivante consiste à créer un scripts de requêtes SQL pour afficher la carte voulue avec les données pertinentes.
Dans un 1er temps, les requêtes peuvent mises au point dans PostgreSQL puis lorsque leur résultat est correct, on peut les lancer dans QGIS pour visualiser les données.



### 1. Tags utilisés

Après différentes recherches sur le wiki OpenStreetMap, les tags suivants ont été retenus pour leur pertinence, dans le contexte d’une base de données « voirie » :



**Highway** 

_Routes principales :_

- highway=motorway
- highway=trunk
- highway=primary
- highway=secondary
- highway=tertiary
- highway=unclassified
- highway=residential
- highway=service


_Routes de liaison :_

- highway=motorway_link
- highway=trunk_link
- highway=primary_link
- highway=secondary_link
- highway=tertiary_link


_Routes spéciales :_

- highway=living_street
- highway=track
- highway=road
- highway=path

- sidewalk=both/left/right/no (trottoirs)


_Autres_

- highway=escape
- highway=give_way
- highway=mini_roundabout
- highway=turning_circle
- highway=motorway_junction
- highway=passing_place
- highway=rest_area



**Cycleway**

- cycleway=lane
- cycleway=track
- cycleway=shared_busway
- oneway=yes/no
- oneway:bicycle=yes/no
- cycleway=opposite_lane
- cycleway=path
- highway=living_street

- amenity=bicycle_parking
- amenity=bicycle_rental
- amenity=compressed_air



**Footway**

- highway=footway
- highway=pedestrian
- footway=sidewalk
- footway=crossing


Les keys et values utilisées sont référencées aux adresses suivantes (il y a également d’autres keys et values plus spécifiques) :

Highway
http://wiki.openstreetmap.org/wiki/Key:highway
Cycleway
http://wiki.openstreetmap.org/wiki/Key:cycleway
Footway
http://wiki.openstreetmap.org/wiki/Key:footway



### 2. Syntaxe des requêtes SQL

Les requêtes SQL utilisées ont pour but de rechercher les combinaisons « key=value » dans la colonne « Tags hstore » de la table souhaitée.

Les deux syntaxes possibles sont les suivantes :

> _(1)_
> _select * from ways where tags @> ‘"highway" => "motorway"’ ::hstore	_
> _ou_
> _(2)_
> _select * from ways where tags -> ‘highway’ = ’motorway’::hstore_

Ici, on sélectionne tous les champs (*) dans la table « ways » dont la colonne tags comprend « highway=motorway ». Puis on termine la requête par «::hstore » puisque l’on travaille sur une donnée hstore. À noter que les données ainsi obtenues peuvent posséder plusieurs tags.

On utilisera la syntaxe (1) pour la majorité des requêtes, et la syntaxe (2) pour les requêtes de restriction (différent de, n’appartient pas à, etc).


Nous allons donc définir une requête permettant de regrouper toutes les ways de voirie dans une seule couche, de même pour les nodes.



**2.1. Requête SQL – Ways**


Highway
> _select * from ways where tags @> '"highway"=>"motorway"'_

> _or tags @> '"highway"=>"trunk"'_

> _or tags @> '"highway"=>"primary"'_

> _or tags @> '"highway"=>"secondary"'_

> _or tags @> '"highway"=>"tertiary"'_

> _or tags @> '"highway"=>"unclassified"'_

> _or tags @> '"highway"=>"residential"'_

> _or tags @> '"highway"=>"service"'		_

> _or tags @> '"highway"=>"motorway_link"'_

> _or tags @> '"highway"=>"trunk_link"'_

> _or tags @> '"highway"=>"primary_link"'_

> _or tags @> '"highway"=>"secondary_link"'_

> _or tags @> '"highway"=>"tertiary_link"'		_

> _or tags @> '"highway"=>"living_street"'_

> _or tags @> '"highway"=>"track"'_

> _or tags @> '"highway"=>"road"'			_

> _or tags @> '"highway"=>"path"'	_

> _or tags @> '"junction"="roundabout"'		_

> _except _
> _select * from ways where tags -> 'motor_vehicle' = 'no'_



Cycleway
> _select * from ways where tags @> '"highway"=>"cycleway"'_

> _or tags @>'"cycleway"=>"track"'_

> _or tags @> '"cycleway"=>"lane"'_

> _or tags @> '"cycleway"=>"shared_busway"'_

> _except_
> _select * from ways where tags -> 'bicycle' = 'no'_



Footway
> _select * from ways where tags @> '"highway"=>"footway"'_

> _or tags @> '"highway"=>"pedestrian"'_

> _except_
> _select * from ways where tags -> 'foot' = 'no'_


On utilise « or » pour sélectionner les données ayant le tag « highway=motorway » ainsi que les données ayant le tag « highway=primary » par exemple. C’est une commande additive.

On utilise « except » pour retirer certaines données de notre base. Dans notre cas, on veut toutes les données de voirie « highway » accessibles au véhicules à moteur, on retire donc les données ayant le tag « moto_vehicle=no » qui indique que les véhicules sont interdits, ne laissant ainsi que les routes accessibles aux véhicules à moteur. Il en va de même pour les vélos (bicycle=no) et les piétons (foot=no).

Notons que les lignes de requête « except » utilisent la syntaxe (2), car on doit utiliser le signe «!= » signifiant « différent de », qu’il n’est pas possible de faire avec une syntaxe (1) puisque le signe = se représente « => ». De plus, la requête étant terminée par cette syntaxe (2), il n’est pas nécessaire d’ajouter «::hstore » (qui doit être ajouté à la fin d’une requête utilisant la syntaxe (1) ).



**2.2. Requête SQL - Nodes**


> _select * from nodes where tags @> '"highway"=>"escape"'_

> _or tags @> '"highway"=>"give_way"'_

> _or tags @> '"highway"=>"mini_roundabout"'_

> _or tags @> '"highway"=>"turning_circle"'_

> _or tags @> '"highway"=>"motorway_junction"'_

> _or tags @> '"highway"=>"passing_place"'_

> _or tags @> '"highway"=>"rest_area"'_

> _or tags @> '"highway"=>"speed_camera"'_

> _or tags @> '"highway"=>"services"'_

> _or tags @> '"highway"=>"traffic_signals_

> _or tags @> '"amenity"=>"bicycle_parking"'_

> _or tags @> '"amenity"=>"bicycle_rental"'_

> _or tags @> '"shop"=>"bicycle"'_

> _or tags @> '"amenity"=>"compressed_air"'_

> _or tags @> '"compressed_air"=>"yes"'_

> _or tags @> '"service:bicycle:pump"=>"yes"'::hstore_




## **IV. Charger les données dans QGIS et charger le fond de carte**


Avant de lancer les requêtes, nous allons charger le fond de carte. Nous utiliserons le fond de carte OSM Mapnik. Attention, charger ce fond de carte modifie le système de coordonnées de référence, qui devient EPSG:3857, WGS 84 Pseudo-mercator. Veillez donc à bien conserver ce système de coordonnées à chaque utilisation.

Pour charger le fond de carte OSM Mapnik, allez dans l’onglet « Internet » → « QuickMapServices » → « OSM » → « OSM Mapnik ».
Si vous ne possédez par le plugin « QuickMapServices », il suffit d’aller dans l’onglet « Extension » → « Installer/Gérer les extensions » puis rechercher « QuickMapServices ».

Une fois la carte chargée, nous allons lancer les requêtes. Pour cela, allez dans  l’onglet « Base de données » → « Gestionnaire de base de données » → « Gestionnaire de base de données ».
Une fenêtre s’ouvre.
Sélectionner « PostGIS » → « Votre base de données » puis sélectionnez le schéma « Public ». 
Ensuite, cliquez sur la deuxième icône en haut à gauche « Fenêtre SQL », copiez-collez votre requête dans la fenêtre du haut et exécutez-là.

Une fois les résultats obtenus, cliquez sur « Charger en tant que nouvelle couche », cochez « Colonne(s) avec des valeurs uniques » et sélectionnez « ID ». Cochez « Colonne de géométrie » puis « Geom » pour les Nodes, et « Linestring » pour les Ways.

Nommez votre couche et cliquez sur « Charger ! ».

Votre couche est désormais visible sur QGIS.



## **V. Exporter les données**


### **1. Export au format shapefile**

Pour exporter les données, nous utilisons « ogr2ogr ». Vous devez donc avoir au préalable installé ce logiciel sur votre machine. 

Ensuite, il suffit d’ouvrir un terminal, et d’exécuter la commande suivante :

> _ogr2ogr -f "ESRI Shapefile" NOM_FICHIER_DE_SORTIE (ex: /home/dcedi/documents/data/Test1_epsg3857.shp) PG:"host=N° D’HOST user=NOM_USER dbname=NOM_DB password=MOT_DE_PASSE" -sql " VOTRE_REQUÊTE " -s_srs epsg:4326 -a_srs epsg:4326_	

(epsg:4326 = le système de coordonnées de référence de votre jeu de données, visible dans PostgreSQL dans le « Panneau SQL »  après avoir sélectionné la table adéquate → « linestring geometry(Geometry,4326) ».


Exemple avec une requête courte : 

> _ogr2ogr -f "ESRI Shapefile" /home/dcedi/documents/data/Test1_epsg3857.shp PG:"host=127.0.0.1 user=deus dbname=aix password=deus" -sql "select * from ways where tags @> '"highway"=>"motorway"'_

> _or tags @> '"highway"=>"trunk"'_

> _or tags @> '"highway"=>"primary"'_

> _or tags @> '"highway"=>"secondary"'_

> _except_
> _select * from ways where tags -> 'motor_vehicle' = 'no'" -s_srs epsg:4326 -a_srs epsg:4326_


Cette commande permet d’exporter votre jeu de données PostgreSQL au format Shapefile (.shp).

Pour exporter votre jeu de données sous une autre extension (.pbf, .gpx, etc), se référer à : 
http://www.gdal.org/ogr_formats.html. Des variantes dans le script peuvent apparaître en fonction de l’extension voulue. Toutes les extensions ne sont pas disponibles  en sortie, vérifier grâce à la colonne « creation ».

Conseil : Noter le système de coordonnées de référence (dans l’exemple : EPSG:3857) dans le nom du fichier permet de se rappeler de la projection à utiliser.



### **2. Compression des fichiers au format zip**


Pour compresser les fichiers préalablement exportés en shapefile, nous utiliserons « p7zip ».
Consulter la page : https://doc.ubuntu-fr.org/p7zip pour les instructions d’installation (Installer le package « p7zip-full »). 

Pour compresser les fichiers, nous utilisons un terminal en ligne de commande.
La commande est la suivante : > _7z a <archive> <fichiers>_

Exemple de requête : 

> _7z a /home/dcedi/documents/data/Exports/BD_zip /home/dcedi/documents/data/Exports/aix_shapefile/nodes.shp /home/dcedi/documents/data/Exports/aix_shapefile/ways_highway.shp /home/dcedi/documents/data/Exports/aix_shapefile/ways_cycleway.shp /home/dcedi/documents/data/Exports/aix_shapefile/ways_footway.shp_

Cette commande permet de compresser les fichiers nodes.shp, ways_highway.shp, ways_cycleway.shp et ways_footway.shp dans un nouveau fichier nommé BD_zip et localisé à /home/dcedi/documents/data/Exports.

Une fois la commande exécutée dans le terminal, les fichiers sont zippés.















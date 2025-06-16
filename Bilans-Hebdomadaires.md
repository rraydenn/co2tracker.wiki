# Semaine du 03/03

[Répartition des rôles dans le groupe](equipe)

[Création de maquettes sur figma](https://www.figma.com/proto/mFhgkX5wZkRPOwLQ8WmrZ0/Maquette-pierre?node-id=0-1&t=t8kvlUFK35cCPV2p-1)

[Rédaction des cas d'utilisations: user stories](ux)

Choix des technologies et environnements de travail:
- PostgreSQL pour la BD
- Spring pour le back
- React.js pour le front
- sur les machines perso: VSCode

Choix de l'organisation de la base de données: une partie "données émissions CO2" avec les valeurs pour chaque mode de transport, et une partie "utilisateurs", avec des itinéraires sauvegardés par les utilisateurs p.e.

Point(s) de blocage:

Choix de l'API pour la carte et les itinéraires:
- OSM, google, leaflet, mapbox ?
- pour les itinéraires, aucune API ne propose de support natif pour tous les modes de transport (pas d'avions et de bateaux pour la majorité)
-> utiliser plusieurs API ? ORS/Google Maps API + MarineTraffic + SkyVector ?


# Semaine du 24/03

## Réunion du 25/03

Objectifs de la semaine:  
- mise en place de l'issues board
- mise en place de sonarqube
- trouver le nom du site (temp: co2_tracker)
- mise en place du script ci/cd
- premières modifications de la VM
- première maquette de site ?

## Réunion du 28/03

Retour sur le choix de l'API (semaine du 03/03):  
Leaflet pour la map, Leaflet Routing Machine pour le routage.  
Pour les avions et les bateaux, on passera par un calcul de distance à vol d'oiseau (direct pour les avions, côte à côte pour les bateaux) et on ajoutera que les valeurs sont approximatives dans les résultats.

Issues Board:  
Toutes les issues du front ont été créées, et quelques issues pour la VM et le back.  
Màj : Fin issue #8, issue #2, issue #3.

SonarQube:  
En cours pendant la réunion -> premier test SonarQube passé.

Nom du site:  
CO2 Tracker pour le moment

CI/CD:  
OK + gestion SonarQube en cours + gestion des variables d'environnement en cours

VM:  
Redirection nginx vers le site en http, HTTPS en cours.

Maquette de site:  
Choix de VueJS pour le front au final  
Projet vue créé dans le [repo](https://forge.univ-lyon1.fr/groupe-5-mif10-2024-2025/mif10-grp5-2024-2025/-/tree/main/frontend?ref_type=heads)  
[Maquette de front](https://forge.univ-lyon1.fr/groupe-5-mif10-2024-2025/mif10-grp5-2024-2025/-/tree/main/maquette-front?ref_type=heads) en html/css/js créée, à adapter en vue la semaine prochaine.

Utilisation de [GitFlow](GitFlow).

# Semaine du 31/03

## Réunion du 01/04

Objectifs de la semaine:  
- mise en place de la base de donnée
- installation postgres pour tous et configuration backfrontend (fait lors de la réunion)
- transferer le site de maquette à frontend en vue (via des modules) 
- Pouvoir connecter un user en local puis sur la base de donnée depuis le site
- Ameliorer le géocodeur pour avoir bateau et avion

## Réunion du 04/04

Màj Issues: Fin issue #4, issue #24, issue #25, issue #27, issue #28
Ajout d'issues pour le front

Mise en place de la base de données:  
Disponible en local, implémentation en production prévue

Frontend (pas encore en production) :  
Transfert de la map en vueJS fait, connexion en local (pas encore en production). Bateau et avion implémentés dans le geocoder.

VM:  
Passage en HTTPS fait.

# Semaine du 21/04

## Réunion du 22/04

Objectifs de la semaine:  
- Ajout de teste (sonarqube)
- Developpement de l'API backend
- Developpement front 
Changer API pour géocodeur (l'ancien gratuit avait des temps de réponses trop variable)
Statistiques de chaque voyage
Better User : historique, sauvegarde de voyage, ...

    

## Réunion du 25/04

Deployment sur VM OK

Backend : 
- Sonarqube Ok, Testes unitaires à developper
- API (Routes etc) OK

Frontend : 
- New API pour géocodeur
- Rework architecture site en component JS OK  

Mise à jour issues board: #18, #20, #21, #32; #33, #36

# Semaine du 19/05

## Réunion du 20/05

Dernier retour sur le code  
Dernière mise à jour du issues board: #5, #6, #7, #9, #12, #22, #26, #29, #31, #34 et #35  
Discussion à propos de la soutenance (organisation, etc)

Soutenance Vendredi 23/05 16h60

Objectifs de la semaine de rendu :  
- Quelques slides de présentation
- Préparation démo
- Préparation de ce qu'on as à dire chacun (fonctionalité, méthode de code...)
```
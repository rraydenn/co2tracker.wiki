### **Maquette** (début d'idée)

![MIF10](uploads/632d21e532e008ce09c1f63051aad6a9/MIF10.png)

[Lien figma](https://www.figma.com/proto/0xDoyDMSH3t4oQiNEIyn8r/Maquette-1---Draft?node-id=0-1&t=qeNO4TvCkXIaFnPe-1)

## Objectifs et Cible Utilisateur

L’objectif principal de cette application Web est de permettre aux utilisateurs de comparer les émissions de CO2 générées par un trajet en fonction des différents modes de transport. Que ce soit pour un déplacement local (à pied, à vélo, en trottinette, en voiture ou en transports en commun), national (en voiture, en train ou en avion), ou même international (avion, bateau), l’application fournira une estimation précise des émissions carbones associées. L’ambition est d’aider chacun à faire des choix de transport plus éclairés en tenant compte de leur impact environnemental.

Cette plateforme s’adresse au grand public et est conçue pour être intuitive et accessible. Elle permettra aux utilisateurs de visualiser rapidement l’empreinte carbone de leurs trajets grâce à des cartes interactives, des comparaisons sous forme de graphiques et des résumés concis. L’application offrira également la possibilité d’enregistrer ses trajets, de consulter un historique personnel des émissions, et même de comparer ses performances avec d’autres utilisateurs. Les développeurs et administrateurs pourront maintenir et enrichir la base de données en mettant à jour les coefficients de calcul en fonction des évolutions technologiques et des nouveaux moyens de transport.

Grâce à une interface ergonomique et des fonctionnalités avancées (recherche d’itinéraire, export de résultats, gestion de compte, suivi des émissions sur une période donnée, etc.), cette application se veut un outil essentiel pour toute personne soucieuse de réduire son empreinte carbone et d’optimiser ses déplacements.

### User story


"Utilisation de base" :

En tant qu'Utilisateur Lambda, Je veux pouvoir consulter rapidement le co2 émis par mon trajet actuelle et pouvoir voir les alternatives. Afin d'être certain de choisir le meilleur chemin et le meilleur moyen de transport.


"Carte" :

En tant que Nouvel Utilisateur, Je veux pouvoir placer mon départ et ma destination sur la carte et que cela me trace le chemin automatiquement. Afin de trouver le chemin le plus optimisé.


"Comparaison" :

En tant qu'Utilisateur Lambda, Je veux pouvoir me rendre compte de l'équivalent co2 émis via des graphs comparatif. Afin de me rendre compte de la réalité de ce que ce trajet émet.


"Compte" :

En tant qu'Utilisateur Régulier
Je veux que le site garde mes données en mémoires
Afin de ne pas avoir à les réécrire à chaque fois.


"Development Frontend" :

En tant que Développeur du Frontend, Je veux que la base de données soit déjà remplie de : ratio km/co2 par véhicule, etc... Afin que l'application n'ai besoin que du nombre de km parcouru et le type de véhicule pour calculer facilement la consommation en co2 (avec une simple requête)


"Résumé" :

En tant qu’utilisateur ponctuel, je souhaite pouvoir afficher les résultats sous forme de résumé afin d’obtenir une réponse rapide et concise.


"Exporter resultats" :

En tant qu’utilisateur, je souhaite pouvoir exporter les résultats (pdf, image, lien à partager?) afin de pouvoir partager facilement mon idée de trajet.


"Seul ou plusieurs personnes" :

En tant qu’utilisateur, je souhaite pouvoir indiquer si je voyage seul ou avec plusieurs personnes afin d’adapter les calculs d’émissions de CO2 par personne.


"Mise à jour des données" :

En tant que Développeur (Chargé de maintenance),je souhaite pouvoir mettre à jour les coûts de transport,
afin que les utilisateurs puissent comparer les technologies récentes en temps réel.


"Selection Mode Deplacement" :

En tant qu'utilisateur,je souhaite pouvoir sélectionner différents modes de déplacement,
afin de pouvoir les comparer.


"Recherche d’une destination" :

En tant qu’utilisateur, je veux pouvoir rechercher une destination en entrant une adresse dans une barre de recherche, avec des suggestions en temps réel, afin de trouver plus rapidement mon itinéraire.


"Localisation automatique" :

En tant qu’utilisateur, je veux pouvoir utiliser un bouton de localisation pour détecter ma position actuelle, afin d’éviter de saisir manuellement mon adresse de départ.


"Adresses fréquentes" :

En tant qu’utilisateur, je veux pouvoir enregistrer mes adresses fréquentes (ex. : domicile, travail, restaurants favoris) afin d’y accéder plus rapidement sans devoir les saisir à chaque fois.


"Estimation émissions sur une période" :

En tant qu’utilisateur connecté, je veux voir un résumé de mes émissions de CO2 sur une période de temps donnée, afin d’ajuster mes habitudes de transports.


"Budget carbone" :

En tant qu’utilisateur connecté, je veux pouvoir fixer un objectif d’émission maximal pour une période donnée, afin de  limiter mon empreinte carbone et optimiser mes déplacements.


"Historique" :

En tant qu’utilisateur connecté et régulier, je souhaite afficher l’historique de mes trajets (recherches sous forme de tableau) afin de voir mon bilan d’émission et de modifier le nombre de trajets fait avec la stratégie que j’ai employée.


"Comparaison entre utilisateurs" :

En tant qu’utilisateur connecté, je souhaite comparer mon émission de co2 avec les autres utilisateurs et voir à quel endroit je me situe (Classement).

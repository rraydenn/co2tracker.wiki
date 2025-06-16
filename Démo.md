# :clapper: Démo du Projet – Plan de Présentation

## :link: Accès

- **Lien vers la VM :** *lien non fonctionnel*

## :white_check_mark: Préparatifs Avant la Démo

- :white_check_mark: Page d’accueil avec la VM fonctionnelle
- :white_check_mark: Version locale opérationnelle avec un compte de test
- :white_check_mark: Vidéo de démonstration de secours en cas de problème
- :white_check_mark: Page Wiki ouverte pour support

> :warning: **Si la VM ne fonctionne pas correctement**, expliquer que le front est déployé mais que le back n’est pas encore connecté. Dans ce cas, **basculer sur la version locale** pour la démonstration complète.

# 🎞️ Plan des Slides & Déroulé de la Démo

---

## 📄 Slide 1 – Page de base

Introduction au projet, contexte, objectifs.

---

## 🕓 Slide 2 – Timeline

- Présentation de la timeline du projet.
- Possibilité de montrer la **page Wiki de l’équipe** pour illustrer la répartition des rôles.

---

## 🌱 Slide 3 – Git Flow

🎤 *Présenté par anon1*

- Présentation du processus Git Flow adopté dans le projet.
- Branches utilisées : `main`, `develop`, `feature/*`, `hotfix/*`, etc.
- Explication du workflow collaboratif.

---

## 📦 Slide 4 – Dépendances

- Listing des principales dépendances utilisées (backend et frontend).
- Outils tiers, bibliothèques, APIs externes.
- Fichier `package.json`, `requirements.txt`, etc.

---

## 🛠️ Slide 5 – Backend + Tests

> 💡 Présentation possible à l’oral sans slide dédiée.

- Affichage de la documentation générée : `/api/docs`
- Présentation des routes principales.
- Tests mis en place (unitaires, d’intégration, outils utilisés).

---

## 🎨 Slide 6 – Frontend

- Présentation de la structure du frontend.
- Technologies utilisées : Vue.js, composants personnalisés, etc.
- Gestion des états, interaction avec les APIs, affichage dynamique.

---

## 🔄 Slide 7 – Transition vers la Démo

- Préparer la transition vers la démonstration en live.
- Rappel du contexte fonctionnel (recherche d'itinéraires, création de compte, stats CO₂...).

---

## ✅ Slide 8 – Fin

- Résumé des points clés.
- Possibles pistes d'amélioration ou prochaines étapes.
- Remerciements.

---

# 🧪 Démo – Scénario détaillé

## 🏠 Départ : Page d’accueil

1. **Premier itinéraire**
   - Mode : voiture
   - Trajet : Paris → Lyon (saisi à la main via le formulaire)
   - ➤ Affichage des résultats
   - ➤ Utilisation de la fonction *Clear*

2. **Deuxième itinéraire**
   - Mode : avion
   - Trajet : Paris → New York (clic direct sur la carte)
   - ➤ Affichage des résultats

---

## 🔐 Page Connexion

1. **Connexion sur un compte existant**
   - ➤ Affichage des trajets sauvegardés dans le compte
   - ➤ Déconnexion

2. **Création d’un nouveau compte**
   - Nom : `Utilisateur`
   - Email : `demo@exemple.com`
   - Mot de passe : `1234`
   - ➤ Connexion
   - ➤ Affichage d’un compte vierge
   - ➤ Retour sur la page principale

---

## 🚗 3ème Itinéraire

- Mode : voiture
- Trajet : Paris → Lyon (cette fois via clic sur la carte)
- ➤ Affichage des résultats
- ➤ Sauvegarde du trajet

---

## 👤 Page Compte

- ➤ Affichage du compte avec le trajet fraîchement sauvegardé
- ➤ Déconnexion

---

## 🔁 Connexion à un autre compte

- ➤ Vérification de la mise à jour du classement
- ➤ Suppression d’un trajet

---


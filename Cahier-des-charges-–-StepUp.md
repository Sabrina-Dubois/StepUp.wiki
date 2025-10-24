# Cahier des charges – StepUp

**Nom du projet** : StepUp  
**Version** : 0.1 
**Date** : 24/10/2025  
**Auteur** : Sabrina Dubois  

---

## 1️⃣ Objectif du projet

Créer une **application mobile** permettant aux utilisateurs de :  
- Créer et suivre des micro-habitudes quotidiennes  
- Recevoir des rappels et notifications  
- Suivre leur progression et leurs statistiques  
- Monétiser l’application via des publicités (AdMob)  
- Proposer des **habitudes pré-remplies par catégorie** pour aider à démarrer  

Technologies : **React Native** (front-end) + **Firebase** (back-end).  

---

## 2️⃣ Fonctionnalités principales

### 2.1 Authentification
- Inscription / connexion avec email et mot de passe  
- Gestion des profils utilisateurs  

### 2.2 Gestion des habitudes
- Ajouter, modifier, supprimer des micro-habitudes  
- Marquer les habitudes comme réalisées  
- Historique journalier des habitudes  
- Notifications push pour rappel  
- **Création libre** ou **choix parmi des idées pré-remplies**  

### 2.3 Statistiques et progression
- Afficher le nombre d’habitudes complétées par jour/semaine  
- Récompenses ou badges pour les objectifs atteints  

### 2.4 Monétisation
- Intégration de **bannières et interstitiels AdMob**  
- Gestion de la visibilité des pubs selon les écrans  

---

## 3️⃣ Catégories et idées d’habitudes pré-remplies

| Catégorie        | Exemples d’habitudes |
|-----------------|--------------------|
| Santé            | Boire 1,5L d’eau, marcher 10 min, méditer 5 min |
| Productivité     | Faire sa to-do list, lire 10 pages d’un livre, planifier la journée |
| Bien-être        | Écrire un journal, se déconnecter 1h, écouter de la musique relaxante |
| Apprentissage    | Apprendre 5 mots d’une langue, regarder une vidéo éducative, coder 20 min |
| Fitness          | 10 squats, 15 pompes, 5 min étirement |
| Bricolage        | Ranger un tiroir, réparer un objet, créer un DIY simple |
---

## 4️⃣ Architecture technique

### Front-end
- **React Native**  
- Écrans principaux :  
  1. **Login / Inscription**  
  2. **Dashboard** (tableau de bord avec les habitudes)  
  3. **Ajouter / Modifier habitude** (création libre ou pré-remplie)  
  4. **Historique / Statistiques**  
  5. **Profil / Paramètres**  

### Back-end
- **Firebase**  
  - Firestore : stockage des données  
  - Auth : gestion des utilisateurs  
  - Cloud Messaging : notifications push  
  - Cloud Functions : logique additionnelle si nécessaire  

---

## 5️⃣ Structure de la base de données (Firestore)

- **users** : informations des utilisateurs (nom, email, date d’inscription…)  
- **habits** : habitudes par utilisateur (nom, catégorie, fréquence, état quotidien…)  
- **history** : historique quotidien des habitudes (date, statut)  
- **rewards** : badges ou récompenses obtenus  

---

## 6️⃣ Cahier graphique / maquettes

- **Zoning à prévoir** :  
  - Barre de navigation (Dashboard, Historique, Profil)  
  - Liste d’habitudes avec case à cocher pour “fait aujourd’hui”  
  - Bouton d’ajout rapide d’habitude  
  - Écran de statistiques avec graphiques simples  
  - Écran profil / paramètres  
  - Écran création d’habitude avec :  
    - Création libre  
    - Choix parmi catégories et idées pré-remplies  

- **Maquettes** :  
  - Style simple, minimaliste  
  - Couleurs douces, typographie claire  
  - Prévoir espace pour les pubs  

---

## 7️⃣ Livrables

- Repo GitHub StepUp avec :  
  - `README.md`  
  - `.gitignore`  
  - `LICENSE` (All rights reserved)  
  - Structure `/src` : `/components`, `/screens`

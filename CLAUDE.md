# 📋 Règles du projet Petory (CLAUDE.md)

Ce document définit les conventions techniques et qualité à respecter sur l'ensemble du projet.

## 1. Structure & HTML5 Sémantique
* Utiliser systématiquement les balises sémantiques HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
* Respecter la hiérarchie logique des titres (un seul `<h1>` par page, suivi de `<h2>`, `<h3>`, etc.).
* Chaque champ de formulaire (`<input>`) doit être associé à un `<label>` explicite.

## 2. Accessibilité (RGAA / WCAG niveau AA)
* **Contrastes :** Ratio de contraste minimum de **4.5:1** pour le texte normal et **3:1** pour les textes larges ou composants d'interface.
* **Images :** Renseigner un attribut `alt` pertinent sur toutes les images informatives (ou `alt=""` pour les images purement décoratives).
* **Navigation clavier :** Tous les éléments interactifs (liens, boutons, champs) doivent être accessibles au clavier avec un indicateur de focus (`:focus-visible`) bien visible.
* **Taille des cibles :** Zones cliquables d'au moins 44x44px sur mobile.

## 3. Conventions Git & Workflow
* **Branches principales :**
  * `main` : code prêt pour la production.
  * `dev` : branche d'intégration pour le développement en cours.
  * `feat/<nom-fonctionnalite>` : une branche dédiée par nouvelle fonctionnalité (ex: `feat/catalogue-animaux`).
* **Messages de commit (Conventional Commits) :**
  * `feat:` ajout d'une fonctionnalité
  * `fix:` correction de bug
  * `docs:` mise à jour de la documentation
  * `style:` modifications esthétiques / CSS sans impact logique
* **Sécurité :** Ne jamais commiter le fichier `.env` (toujours utiliser `.env.example` comme modèle).

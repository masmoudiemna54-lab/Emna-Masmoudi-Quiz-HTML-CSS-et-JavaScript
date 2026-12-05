# Quiz sur le cours HTML, CSS et JavaScript

## 1. Description du projet
Ce projet consiste à développer une application web de quiz interactif réalisée en HTML5, CSS3 et JavaScript pur (sans frameworks). L'objectif est de permettre aux utilisateurs de tester leurs connaissances sur les fondamentaux du développement web front-end à travers une série de questions à choix multiples (QCM), avec un système de chronométrage, un affichage du score et une correction détaillée.

## 2. Fonctionnalités principales
- **Quiz interactif (QCM) :** Série de questions portant sur HTML, CSS et JavaScript.
- **Chronomètre intégré :** Compte à rebours de 15 secondes pour répondre à chaque question.
- **Calcul et affichage du score :** Évaluation instantanée des réponses et affichage du score final.
- **Correction des réponses :** Indication visuelle des bonnes et mauvaises réponses à la fin du quiz.
- **Sauvegarde locale :** Conservation du meilleur score obtenu grâce au stockage local du navigateur (`localStorage`).
- **Interface responsive et animée :** Design clair et adapté aux différents écrans avec des transitions CSS.

## 3. Lien vers la page GitHub Pages (rendu final)
[Accéder au Quiz en ligne](https://masmoudiemna54-lab.github.io/Emna-Masmoudi-Quiz-HTML-CSS-et-JavaScript/)

Lien direct : `https://masmoudiemna54-lab.github.io/Emna-Masmoudi-Quiz-HTML-CSS-et-JavaScript/`

## 4. Nouveautés explorées
- Manipulation dynamique du DOM en JavaScript et gestion avancée des événements utilisateurs.
- Utilisation des fonctions temporelles (`setInterval` et `clearInterval`) pour la mise en place du chronomètre.
- Découverte et utilisation de l'API `localStorage` pour la persistance des données côté client.
- Hébergement et déploiement d'un projet web statique via GitHub et GitHub Pages.

## 5. Difficultés rencontrées
- **Gestion du chronomètre :** Synchronisation du temps restant lors du passage rapide d'une question à la suivante ou lorsque le temps expire.
- **Validation et affichage des corrections :** S'assurer que l'utilisateur ne puisse pas cliquer plusieurs fois sur les choix après avoir validé une réponse.
- **Déploiement sur GitHub :** Compréhension du suivi des versions (*commits*) et de la configuration de la branche de publication sur GitHub Pages.

## 6. Solutions apportées
- Réinitialisation systématique du timer (`clearInterval`) avant chaque nouvelle question et désactivation des boutons de réponse dès qu'un choix est effectué.
- Tests réguliers sur le navigateur à l'aide de la console développeur (`F12`) pour corriger les erreurs de logique JavaScript.
- Structuration progressive du projet et réalisation de plusieurs *commits* réguliers pour documenter chaque étape d'avancement.

---

## Structure du projet
- `index.html` : Contient la structure HTML, les styles CSS et la logique JavaScript du quiz.
- `README.md` : Contient la présentation et la documentation complète du projet.

## Auteur
**Emna Masmoudi**
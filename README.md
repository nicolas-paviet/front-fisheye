# Fisheye Front-End

## 🇬🇧 Overview
Fisheye is a front-end prototype for an accessible photography marketplace. The application showcases a roster of photographers, lets visitors browse each artist's portfolio, and provides interactions such as sorting, liking media, and exploring a lightbox gallery. The project is built with semantic HTML, modular vanilla JavaScript, and CSS, using a local JSON file as the data source.

## 🇫🇷 Aperçu
Fisheye est un prototype front-end pour une place de marché de photographes accessible. L'application présente une sélection de photographes, permet de parcourir le portfolio de chaque artiste et offre des interactions comme le tri, l'ajout de mentions « j'aime » et la consultation d'une galerie en lightbox. Le projet s'appuie sur du HTML sémantique, du JavaScript modulaire (vanilla) et du CSS, avec un fichier JSON local comme source de données.

---

## 🇬🇧 Features
- **Photographer directory:** Displays all photographers with their location, tagline, and daily rate, powered by `data/photographers.json`.
- **Portfolio pages:** Each photographer page loads their media dynamically and offers keyboard navigation for accessibility.
- **Interactive sorting:** Visitors can reorder the media by popularity, date, or title without leaving the page.
- **Like system:** Individual likes update instantly and contribute to the running total shown in the sticky price/likes panel.
- **Lightbox viewer:** Clicking any photo or video opens a modal lightbox with next/previous controls and keyboard support.
- **Contact modal:** A contact form opens in an overlay and currently logs submitted information to the browser console.

## 🇫🇷 Fonctionnalités
- **Annuaire de photographes :** Affiche tous les photographes avec leur localisation, leur slogan et leur tarif journalier à partir de `data/photographers.json`.
- **Pages portfolio :** Chaque page photographe charge ses médias dynamiquement et propose une navigation clavier pour l'accessibilité.
- **Tri interactif :** Les visiteurs peuvent réordonner les médias par popularité, date ou titre sans rechargement de page.
- **Système de « j'aime » :** Les mentions « j'aime » se mettent à jour instantanément et alimentent le total affiché dans le panneau collant tarif/likes.
- **Visionneuse lightbox :** Un clic sur une photo ou une vidéo ouvre une lightbox avec des contrôles précédent/suivant et la prise en charge du clavier.
- **Formulaire de contact :** Un formulaire en superposition recueille les informations et les consigne actuellement dans la console du navigateur.

---

## 🇬🇧 Getting Started
1. **Clone or download** this repository.
2. Because the application fetches the JSON file, serve the project with a local web server (fetch does not work with the `file://` protocol). Examples:
   - Using [VS Code Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer).
   - Using Node.js: `npx http-server .`
   - Using Python 3: `python -m http.server`.
3. Open `http://localhost:<port>/index.html` in your browser to explore the home page, then follow any photographer card to access their portfolio.

## 🇫🇷 Démarrage
1. **Clonez ou téléchargez** ce dépôt.
2. Comme l'application récupère le fichier JSON, servez le projet avec un serveur web local (la méthode `fetch` ne fonctionne pas en `file://`). Exemples :
   - Avec [VS Code Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer).
   - Avec Node.js : `npx http-server .`
   - Avec Python 3 : `python -m http.server`.
3. Ouvrez `http://localhost:<port>/index.html` dans votre navigateur pour explorer la page d'accueil, puis cliquez sur la carte d'un photographe pour accéder à son portfolio.

---

## 🇬🇧 Project Structure
```

.
├── assets/              # Images and static assets used across the site
├── css/                 # Stylesheets for layout, typography, and components
├── data/photographers.json
│                        # Mock API data for photographers and their media
├── scripts/
│   ├── factories/       # JS classes that generate HTML for photographers and media
│   ├── pages/           # Page-specific controllers (home and photographer pages)
│   └── utils/           # Shared helpers such as the JSON fetch wrapper
├── index.html           # Home page listing all photographers
└── photographer.html    # Template used for individual photographer portfolios

```

## 🇫🇷 Structure du projet
```

.
├── assets/              # Images et ressources statiques utilisées sur le site
├── css/                 # Feuilles de style pour la mise en page, la typographie et les composants
├── data/photographers.json
│                        # Données de l'API fictive pour les photographes et leurs médias
├── scripts/
│   ├── factories/       # Classes JS qui génèrent le HTML des photographes et des médias
│   ├── pages/           # Contrôleurs spécifiques aux pages (accueil et page photographe)
│   └── utils/           # Utilitaires partagés comme l'enveloppe de récupération du JSON
├── index.html           # Page d'accueil listant tous les photographes
└── photographer.html    # Modèle utilisé pour les portfolios individuels

```

---

## 🇬🇧 Additional Notes
- The codebase is intentionally framework-free to highlight vanilla JavaScript patterns.
- Accessibility (keyboard navigation, ARIA roles, focus management) is a key focus of the project.
- Feel free to replace the JSON data or extend the factories if you want to plug the interface into a real API.

## 🇫🇷 Informations complémentaires
- La base de code est volontairement dépourvue de frameworks afin de mettre en valeur les bonnes pratiques en JavaScript natif.
- L'accessibilité (navigation clavier, rôles ARIA, gestion du focus) constitue un axe majeur du projet.
- N'hésitez pas à remplacer les données JSON ou à étendre les factories pour connecter l'interface à une véritable API.



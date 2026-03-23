 Voici un README professionnel et complet pour votre projet :

```markdown
# 📝 Blog API - Gestion d'Articles

[![Node.js](https://img.shields.io/badge/Node.js-20.x-green)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.18.x-blue)](https://expressjs.com/)
[![SQLite](https://img.shields.io/badge/SQLite-5.x-lightblue)](https://www.sqlite.org/)
[![License](https://img.shields.io/badge/License-ISC-yellow)](LICENSE)

API RESTful complète pour la gestion d'articles de blog. Développée avec **Node.js**, **Express** et **SQLite**, cette API permet d'effectuer toutes les opérations CRUD (Créer, Lire, Modifier, Supprimer) ainsi que des fonctionnalités avancées comme la recherche et le filtrage.

---

## ✨ Fonctionnalités

| Fonctionnalité | Description |
|----------------|-------------|
| ➕ **Créer un article** | Ajoutez un nouvel article avec titre, contenu, auteur, catégorie et tags |
| 📖 **Lire tous les articles** | Récupérez la liste complète des articles |
| 🔍 **Lire un article spécifique** | Obtenez les détails d'un article par son ID |
| ✏️ **Modifier un article** | Mettez à jour un article existant |
| 🗑️ **Supprimer un article** | Supprimez définitivement un article |
| 🔎 **Rechercher des articles** | Recherchez par mot-clé dans le titre ou le contenu |
| 🏷️ **Filtrer les articles** | Filtrez par catégorie, auteur ou date |
| 🌐 **Interface Web** | Interface utilisateur intuitive pour interagir avec l'API |

---

## 🏗️ Architecture du Projet

```

blog_API/
├── 📁 src/
│   ├── 📁 config/
│   │   └── 📄 database.js          # Configuration et connexion SQLite
│   ├── 📁 controllers/
│   │   └── 📄 articleController.js # Logique métier des articles
│   ├── 📁 models/
│   │   └── 📄 articleModel.js      # Opérations base de données
│   └── 📁 routes/
│       └── 📄 articleRoutes.js     # Définition des endpoints
├── 📁 public/
│   └── 📄 index.html               # Interface utilisateur
├── 📄 app.js                       # Point d'entrée de l'application
├── 📄 package.json                 # Dépendances et scripts
├── 📄 .gitignore                   # Fichiers ignorés par Git
└── 📄 README.md                    # Documentation

```

### 📐 Architecture MVC (Modèle-Vue-Contrôleur)

```

┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   Routes    │────▶│ Controllers │────▶│   Models    │
│  (Browser)  │◀────│  (Router)   │◀────│  (Business) │◀────│   (SQLite)  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘

```

---

## 🚀 Installation et Configuration

### Prérequis

- **Node.js** (version 14.x ou supérieure) : [Télécharger Node.js](https://nodejs.org/)
- **npm** (inclus avec Node.js)
- **Git** (optionnel) : [Télécharger Git](https://git-scm.com/)

### Étapes d'installation

#### 1. Cloner le dépôt

```bash
git clone https://github.com/audrey25eli-me/Mon-projet-API-blog.git
cd Mon-projet-API-blog
```

2. Installer les dépendances

```bash
npm install
```

3. Démarrer le serveur

```bash
npm start
```

Pour le développement avec rechargement automatique :

```bash
npm run dev
```

4. Accéder à l'application

Interface URL
🌐 Interface Web http://localhost:8888
📡 API http://localhost:8888/api/articles
📄 Article spécifique http://localhost:8888/api/articles/1

---

📡 Documentation de l'API

Endpoints disponibles

Méthode Endpoint Description Corps de la requête
GET /api/articles Récupérer tous les articles -
GET /api/articles/:id Récupérer un article par ID -
GET /api/articles/search?query={texte} Rechercher des articles -
POST /api/articles Créer un nouvel article JSON
PUT /api/articles/:id Modifier un article JSON
DELETE /api/articles/:id Supprimer un article -

🔍 Filtrage et Recherche

Paramètre Description Exemple
category Filtrer par catégorie /api/articles?category=Technologie
author Filtrer par auteur /api/articles?author=John
date Filtrer par date /api/articles?date=2026-03-23
query Recherche par mot-clé /api/articles/search?query=JavaScript

---

📦 Exemples d'utilisation

Créer un article (POST)

Requête :

```bash
curl -X POST http://localhost:8888/api/articles \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Introduction à Node.js",
    "content": "Node.js est un environnement d\'exécution JavaScript...",
    "author": "Audrey ELI",
    "category": "Technologie",
    "tags": "Node.js,JavaScript,Backend"
  }'
```

Réponse :

```json
{
  "id": 1,
  "message": "Article créé avec succès"
}
```

Récupérer tous les articles (GET)

Requête :

```bash
curl http://localhost:8888/api/articles
```

Réponse :

```json
[
  {
    "id": 1,
    "title": "Introduction à Node.js",
    "content": "Node.js est un environnement d'exécution JavaScript...",
    "author": "Audrey ELI",
    "category": "Technologie",
    "tags": "Node.js,JavaScript,Backend",
    "date": "2026-03-23T10:30:00.000Z"
  }
]
```

Modifier un article (PUT)

Requête :

```bash
curl -X PUT http://localhost:8888/api/articles/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Node.js Avancé",
    "content": "Découvrez les concepts avancés de Node.js..."
  }'
```

Supprimer un article (DELETE)

Requête :

```bash
curl -X DELETE http://localhost:8888/api/articles/1
```

---

🗄️ Structure de la Base de Données

Table articles

Colonne Type Description
id INTEGER PRIMARY KEY Identifiant unique
title TEXT NOT NULL Titre de l'article
content TEXT NOT NULL Contenu de l'article
author TEXT NOT NULL Nom de l'auteur
category TEXT NOT NULL Catégorie de l'article
tags TEXT Tags séparés par des virgules
date TEXT NOT NULL Date de publication

---

📋 Codes HTTP Utilisés

Code Signification
200 ✅ OK - Requête réussie
201 ✅ Created - Article créé avec succès
400 ❌ Bad Request - Requête mal formée
404 ❌ Not Found - Article non trouvé
500 ❌ Internal Server Error - Erreur serveur

---

🎨 Interface Utilisateur

L'application inclut une interface web responsive avec :

· ✅ Design moderne avec dégradés et animations
· ✅ Affichage des articles sous forme de cartes
· ✅ Formulaire de création intuitif
· ✅ Recherche en temps réel
· ✅ Filtrage par titre, auteur et catégorie
· ✅ Modal d'édition élégant
· ✅ Messages de confirmation dynamiques
· ✅ Compatible mobile (responsive)

---

🛠️ Technologies Utilisées

Technologie Version Description
Node.js 20.x Environnement d'exécution JavaScript
Express 4.18.x Framework web pour Node.js
SQLite3 5.x Base de données légère et embarquée
CORS 2.8.x Gestion des requêtes cross-origin
Body-Parser 1.20.x Parsing des requêtes JSON
Nodemon 3.x Rechargement automatique (dev)

---

👨‍💻 Auteur

Information Détails
Nom Audrey ELI
Filière INF222 - Développement Backend
UE EC1 - Programmation Web
Email audrey.elmi@example.com
GitHub @audrey25eli-me

---

📝 Travail Académique

Ce projet a été réalisé dans le cadre du TAF 1 de l'UE INF222 - EC1 (Développement Backend).

Objectifs du travail :

· Structurer l'apprentissage du développement web sur CleeRoute
· Développer un esprit critique
· Produire une API Backend complète avec documentation

Date limite : 23/03/2026 à 23h59

---

📄 Licence

Ce projet est sous licence ISC - voir le fichier LICENSE pour plus de détails.

---

🙏 Remerciements

· Charles Njiosseu, PhD Student - Pour l'encadrement et les conseils
· CleeRoute - Pour la plateforme d'apprentissage structuré
· L'équipe pédagogique - Pour les ressources et le suivi

---

🔗 Liens Utiles

Lien URL
Dépôt GitHub https://github.com/audrey25eli-me/Mon-projet-API-blog
Documentation Express https://expressjs.com/
Documentation SQLite https://www.sqlite.org/docs.html
Plateforme CleeRoute https://www.cleeroute.com/

---

📞 Support

Pour toute question ou suggestion concernant ce projet, n'hésitez pas à :

· Ouvrir une issue sur GitHub
· Contacter l'auteur par email
· Consulter la documentation en ligne

---

<div align="center">
  <sub>Built with ❤️ by Audrey ELI | INF222 - EC1 | 2026</sub>
</div>
```

Ce README est complet et professionnel. Il contient :

1. ✅ En-tête avec badges et présentation
2. ✅ Fonctionnalités détaillées
3. ✅ Architecture du projet avec schéma
4. ✅ Installation étape par étape
5. ✅ Documentation API complète
6. ✅ Exemples d'utilisation (curl)
7. ✅ Structure de la base de données
8. ✅ Codes HTTP utilisés
9. ✅ Interface utilisateur description
10. ✅ Technologies utilisées
11. ✅ Informations auteur avec coordonnées
12. ✅ Contexte académique
13. ✅ Licence et remerciements
14. ✅ Liens utiles

Pour l'utiliser :

1. Créez le fichier README.md dans votre dossier
2. Copiez-collez le contenu ci-dessus
3. Remplacez les informations personnelles si nécessaire
4. Commit et push sur GitHub

```powershell
# Créer le fichier README
New-Item README.md

# Ajouter à Git
git add README.md

# Commit
git commit -m "Ajout du README complet"

# Push
git push
```
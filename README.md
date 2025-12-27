# Assistant Éducatif Chatbot 🎓

Un chatbot intelligent conçu pour aider les étudiants en **SRI** (Systèmes et Réseaux Informatiques), **CG** (Comptabilité Gestion) et **ELT** (Électrotechnique) à accéder rapidement à leurs ressources pédagogiques (Cours, TD, TP).

## 🚀 Fonctionnalités

- **Navigation Guidée** : Système de choix interactif (Filière → Module → Ressource).
- **Réponses Intelligentes** : Analyse le contenu des cours (fichiers texte) pour répondre aux questions spécifiques (ex: "C'est quoi un VLAN ?").
- **Interface Moderne** :
  - Chat fluide et réactif.
  - Indicateurs de frappe.
  - Gestion des états (input bloqué tant qu'un module n'est pas choisi).
  - Design soigné (CSS).
- **Synonymes & Contexte** : Comprend des termes variés (ex: "switch" = "commutateur").

## 📂 Structure du Projet

- `index.html` : L'interface principale du chatbot.
- `styles.css` : La feuille de style pour une UI moderne et responsive.
- `script.js` : La logique frontend (gestion de l'UI, appels API, état du chat).
- `index.js` : **Le code Backend (AWS Lambda)**. C'est ce fichier qui contient la logique de réponse et de recherche dans les textes.
- `reseau.html` / `reseau.css` / `reseau.js` : Pages annexes (exemple de bibliothèque de ressources).

## 🛠️ Installation & Déploiement

### 1. Frontend (Site Web)
Ce projet est un site statique. Vous pouvez l'héberger sur n'importe quel serveur web (Apache, Nginx) ou service statique (S3, GitHub Pages, Vercel).
- Ouvrez simplement `index.html` dans votre navigateur pour tester en local.

### 2. Backend (AWS Lambda)
Le cerveau du chatbot se trouve dans `index.js`. Pour le mettre à jour :
1. Connectez-vous à la console **AWS Lambda**.
2. Sélectionnez votre fonction Lambda.
3. Copiez le contenu de `index.js`.
4. Collez-le dans l'éditeur de code de la console AWS.
5. Cliquez sur **Deploy**.

> **Note** : L'URL de l'API est configurée dans `script.js` (variable `API_URL`). Assurez-vous qu'elle correspond à votre API Gateway déployée.

## 📝 Utilisation

1. Lancez le chat.
2. Sélectionnez votre filière (ex: **SRI**).
3. Choisissez un module (ex: **Réseau**).
4. Le champ de texte se débloque.
5. Posez votre question (ex: *"C'est quoi le rôle d'un routeur ?"*) ou demandez une ressource (Cours/TD/TP).

## 💡 Personnalisation

- **Ajouter des cours** : Modifiez la variable `TEXT_SOURCES` dans `index.js` pour ajouter des URLs vers de nouveaux fichiers texte bruts.
- **Modifier les synonymes** : Mettez à jour le dictionnaire `synonyms` dans la fonction `scoreMatch` (`index.js`).
- **Changer le style** : Tout le design est dans `styles.css`.

---
*Projet développé pour faciliter l'apprentissage et l'accès aux connaissances.*

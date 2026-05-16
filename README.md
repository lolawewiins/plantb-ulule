# Plan't B — Page projet Ulule (maquette)

Maquette de la page projet Ulule pour Plan't B, un kit d'hydroponie urbain permettant de cultiver fruits, légumes et herbes frais toute l'année à la maison.

🌱 **Page statique** reproduisant fidèlement le design d'une page projet Ulule (header, structure, contreparties en sidebar, couleurs, typographie).

## 📁 Structure du projet

```
plantb-ulule-site/
├── index.html              # Page principale
├── images/
│   ├── logo-ulule.png      # Logo hibou Ulule (détouré)
│   ├── hero-kit-cuisine.jpg
│   ├── tour-hydroponique.jpg
│   ├── kit-salon.jpg
│   ├── kit-balcon.jpg
│   └── kit-restaurant.jpg
├── vercel.json             # Configuration de déploiement Vercel
├── .gitignore
└── README.md
```

## 🚀 Déploiement sur Vercel via GitHub

### Étape 1 — Pousser le projet sur GitHub

1. Créer un nouveau repository sur [github.com](https://github.com) (par exemple : `plantb-ulule`)
2. Dans un terminal, depuis le dossier du projet :

```bash
git init
git add .
git commit -m "Initial commit - page projet Plan't B"
git branch -M main
git remote add origin https://github.com/TON-USERNAME/plantb-ulule.git
git push -u origin main
```

### Étape 2 — Déployer sur Vercel

1. Aller sur [vercel.com](https://vercel.com) et se connecter avec le compte GitHub
2. Cliquer sur **"Add New..."** → **"Project"**
3. Importer le repository `plantb-ulule`
4. Laisser tous les paramètres par défaut (framework: **Other**, build command: vide, output directory: vide)
5. Cliquer sur **"Deploy"**

⏱️ Le site sera en ligne en moins d'une minute à une adresse du type `https://plantb-ulule.vercel.app`.

### Mise à jour du site

À chaque `git push` sur la branche `main`, Vercel redéploie automatiquement le site.

```bash
# Après avoir modifié des fichiers
git add .
git commit -m "Description de la modification"
git push
```

## 🛠️ Aperçu local

Pour visualiser la page en local avant de pousser :

- **Option simple** : double-clic sur `index.html` (peut bloquer certaines images selon le navigateur)
- **Option recommandée** : lancer un serveur local

```bash
# Avec Python (déjà installé sur Mac/Linux)
python3 -m http.server 8000

# Puis ouvrir http://localhost:8000 dans le navigateur
```

## 📝 Contenu

La page contient :

- **Hero** style Ulule avec titre, vidéo placeholder, jauge à 0 € (mode pré-lancement)
- **Description complète** du projet, problème adressé, fonctionnement
- **Section "Ce que vous pourrez faire pousser"** (8 catégories : tomates, fraises, salades, herbes, etc.)
- **Statistiques visuelles** sur le problème
- **Section restaurants** avec témoignages
- **Budget détaillé** des 10 000 € visés
- **6 contreparties** en sidebar (de 15 € à 290 €)
- **FAQ** avec 6 questions clés

## 📄 Crédits

- Logo Ulule : propriété d'Ulule (utilisé à titre de maquette)
- Visuels du produit : générés via IA pour la maquette
- Design inspiré de la structure officielle des pages projet Ulule

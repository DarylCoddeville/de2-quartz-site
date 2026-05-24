# Guide de démarrage — Site Quartz DE2

Ce dossier (`Quartz_site_DE2`) est un site **Quartz 4** prêt à l'emploi. Le moteur, ta config et tout ton contenu DE2 sont déjà en place. Il te reste à le lancer en local, puis à le publier sur GitHub Pages.

---

## Ce qui est déjà fait pour toi

- Le moteur Quartz a été copié depuis ton ancien site DE1.
- Tes 5 notebooks ont été convertis en HTML et placés dans `quartz/static/nb/`.
- Une page d'accueil et une page par notebook/rapport ont été créées dans `content/`.
- Le rapport de projet est une vraie page Markdown ; les CSV de métriques sont joints comme ressources.
- Un workflow de déploiement GitHub Pages est prêt dans `.github/workflows/deploy.yml`.
- Le site a été testé : il compile sans erreur (47 fichiers générés).

---

## Étape 1 — Prérequis (à installer une seule fois)

1. **Node.js 22** : télécharge-le sur https://nodejs.org (version « LTS » 22.x). Pour vérifier, ouvre un terminal et tape `node --version` → tu dois voir `v22.x`.
2. **Git** : https://git-scm.com/downloads (pour publier sur GitHub).

---

## Étape 2 — Aperçu local du site

Ouvre un terminal (PowerShell ou Terminal) **dans ce dossier**. Pour t'y placer :

```bash
cd "C:\Users\daryl\OneDrive\Documents\Quartz_site\Quartz_site_DE2"
```

Puis lance, **dans l'ordre** :

```bash
npm install
npx quartz build --serve
```

- `npm install` installe les dépendances (à faire seulement la première fois, ~1 min).
- `npx quartz build --serve` construit le site et démarre un serveur local.

Ouvre ensuite ton navigateur sur **http://localhost:8080**. Tu verras ton portfolio. Tant que le serveur tourne, chaque modification dans `content/` est rechargée automatiquement.

Pour arrêter le serveur : `Ctrl + C` dans le terminal.

---

## Étape 3 — Publier sur GitHub Pages

### 3.1 Créer le dépôt sur GitHub
1. Va sur https://github.com/new.
2. Donne-lui un nom, par exemple **`de2-quartz-site`**.
3. Laisse-le vide (pas de README), clique sur **Create repository**.

### 3.2 Régler l'URL du site dans la config
Ouvre `quartz.config.ts` et remplace la ligne `baseUrl` par ton URL réelle, **sans `https://` ni `/` final** :

```ts
baseUrl: "TON-PSEUDO.github.io/de2-quartz-site",
```

(Remplace `TON-PSEUDO` par ton identifiant GitHub et `de2-quartz-site` par le nom exact de ton dépôt.)

### 3.3 Envoyer le code sur GitHub
Dans le terminal, toujours dans ce dossier :

```bash
git init
git add .
git commit -m "Site Quartz DE2 initial"
git branch -M main
git remote add origin https://github.com/TON-PSEUDO/de2-quartz-site.git
git push -u origin main
```

### 3.4 Activer GitHub Pages
1. Sur GitHub, va dans ton dépôt → **Settings** → **Pages**.
2. Sous **Build and deployment** → **Source**, choisis **GitHub Actions**.
3. Le workflow `deploy.yml` se lance automatiquement à chaque `git push`. Suis-le dans l'onglet **Actions**.
4. Une fois terminé (coche verte), ton site est en ligne à l'adresse :
   `https://TON-PSEUDO.github.io/de2-quartz-site`

---

## Mettre à jour le site plus tard

Après toute modification (contenu, config…) :

```bash
git add .
git commit -m "Mise à jour"
git push
```

GitHub Pages se reconstruit tout seul en ~1-2 min.

---

## Mettre à jour un notebook

Si tu modifies un notebook `.ipynb`, il faut régénérer son HTML. Exemple pour le projet :

```bash
jupyter nbconvert --to html --embed-images \
  --output-dir quartz/static/nb/Projet \
  --output DE2_Project_Notebook_EN \
  chemin/vers/DE2_Project_Notebook_EN.ipynb
```

(`pip install nbconvert` si la commande `jupyter` n'existe pas encore.)

---

## Structure du projet (repères)

| Dossier / fichier | Rôle |
|---|---|
| `content/` | Tes pages (Markdown). C'est ici que tu écris. |
| `content/index.md` | Page d'accueil. |
| `quartz/static/nb/` | Les notebooks convertis en HTML (affichés via iframe). |
| `quartz.config.ts` | Titre du site, couleurs, `baseUrl`. |
| `quartz.layout.ts` | Disposition (barre latérale, recherche, graphe…). |
| `.github/workflows/deploy.yml` | Déploiement automatique GitHub Pages. |
| `public/` | Site généré (ne pas éditer, recréé à chaque build). |

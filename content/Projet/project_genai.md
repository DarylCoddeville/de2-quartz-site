---
title: Projet final — Déclaration d'utilisation de l'IA générative
publish: true
permalink: /Projet/project_genai
---
# DE2 — Déclaration d'utilisation de l'IA générative

**Projet :** Projet final DE2 — Track A (CS:GO / HLTV)
**Auteurs :** Coddeville Daryl — Kenzoua Florian
**Date :** Mai 2026

---

## Comment nous avons utilisé l'IA générative

Nous avons utilisé **Claude (Anthropic)**, via l'outil Claude Code CLI, comme **assistant et guide** tout au long du projet. L'IA a servi à nous orienter, à conseiller, à corriger des erreurs et à répondre à nos questions ; l'écriture du code, son exécution et les décisions du projet sont restées de notre fait.

### Tâches pour lesquelles l'IA nous a aidés

| Tâche | Aide apportée par l'IA | Travail réalisé par l'équipe |
|---|---|---|
| Structure du notebook et enchaînement des cellules | A suggéré une organisation des étapes et conseillé sur l'approche des 5 composants | Avons écrit, adapté et testé le code nous-mêmes |
| Fichier de configuration | A conseillé sur la structure YAML, des valeurs de SLO réalistes et des termes de requête propres à CS:GO | Avons fixé les valeurs finales d'après le cahier des charges |
| Structure du rapport | A proposé un plan de sections et un format de tableaux de métriques | Avons rédigé le contenu et renseigné les valeurs mesurées |
| Tokenisation du texte (regex) | A suggéré le motif de normalisation `[^a-z0-9\s]` | Avons vérifié la qualité du résultat sur des échantillons |
| Contrats de schéma (cellule Silver) | A aidé à repérer des erreurs de type et conseillé sur les `.cast()` / `.dropna()` | Avons recoupé avec les types réels des colonnes du CSV |
| Schéma du streaming | A conseillé l'usage d'un `StructType` explicite pour la source fichier | Avons testé sur la sortie CSV réelle |
| Mise en ligne du site (Quartz / GitHub Pages) | A guidé pas à pas le déploiement : conversion des notebooks en HTML, configuration de Quartz, workflow GitHub Actions, et aide à la correction des erreurs | Avons exécuté les commandes, publié le dépôt et vérifié le rendu final |

### Ce que l'IA n'a PAS fait

- **Exécuter le pipeline.** Toute l'exécution, la vérification des sorties et la collecte des métriques ont été réalisées par l'équipe sur la machine locale.
- **Choisir le jeu de données.** Nous avons choisi le Track A (Esports / CS:GO) de manière autonome.
- **Choisir la charge de travail itérative.** Nous avons opté pour le clustering (plutôt qu'une approche par graphe) sur la base de notre propre analyse des données.
- **Renseigner les valeurs mesurées.** Tous les résultats chiffrés du rapport et du journal de métriques proviennent d'exécutions Spark réelles.
- **Prendre les décisions de conception.** L'architecture du pipeline et l'interprétation des résultats relèvent de notre travail.

### Bilan

L'IA générative a joué un rôle de **guide et de conseil** : elle nous a aidés à structurer le projet, à accélérer l'écriture de parties répétitives (cast de schéma, entrées/sorties de fichiers, fonctions utilitaires) et à corriger certaines erreurs. Elle n'a toutefois **pas tout fait** : l'ensemble du code a été écrit ou adapté, compris, exécuté et validé par l'équipe avant la remise. La compréhension du fonctionnement de PySpark, la conception de l'architecture du pipeline et l'interprétation des résultats restent entièrement les nôtres.

# Classification du cancer du sein par ANN et méthode de Taguchi

Projet académique de machine learning consacré à la classification des tumeurs du jeu **Wisconsin Diagnostic Breast Cancer (WDBC)** en deux catégories : bénigne (*B*) ou maligne (*M*). Le travail compare un réseau de neurones artificiels de référence à des modèles optimisés par recherche aléatoire et par plans d'expériences Taguchi.

> **Important :** ce projet est réalisé à des fins pédagogiques. Il ne constitue pas un outil de diagnostic médical.

## Aperçu du pipeline

![Schéma du pipeline de machine learning](Pipeline%20ML.PNG)

## Objectifs

- Explorer et vérifier le jeu de données WDBC.
- Construire un classifieur ANN reproductible avec prétraitement adapté.
- Comparer une configuration de référence (*Baseline*), une recherche aléatoire d'hyperparamètres (*Tuning*) et l'approche Taguchi.
- Évaluer les modèles avec des métriques adaptées à la classification binaire et à la détection des cas malins.
- Documenter les limites des comparaisons statistiques et éviter les fuites entre entraînement, validation et test.

## Données

Le projet utilise le jeu WDBC du **UCI Machine Learning Repository** : 569 observations, 30 caractéristiques numériques calculées à partir d'images de noyaux cellulaires, un identifiant et une cible diagnostique. Le jeu contient 357 cas bénins et 212 cas malins.

Le notebook vérifie la structure, les étiquettes, les dimensions et la provenance des données. Il ne remplace pas silencieusement une source indisponible par une autre : si le téléchargement officiel échoue, l'exécution demande une source locale explicite.

## Méthodologie de travail : ARES, inspirée de CRISP-DM

**ARES** est le nom donné ici à un cadre de travail pédagogique propre à ce projet ; ce n'est pas une norme ML publiée. Il reprend les bonnes pratiques du cycle **CRISP-DM** et les adapte à une classification supervisée :

| Étape ARES | Application dans le projet |
|---|---|
| **A — Analyse** | Comprendre l'objectif, vérifier la provenance et la qualité du WDBC, explorer les distributions, les classes et les corrélations. |
| **R — Répartition raisonnée** | Séparer les données de façon stratifiée en train/validation/test (70/15/15), fixer les graines et isoler le test jusqu'à l'évaluation finale. |
| **E — Entraînement reproductible** | Ajuster la standardisation sur le train seulement, construire l'ANN, appliquer l'arrêt précoce et comparer la Baseline, la recherche aléatoire et les plans Taguchi. |
| **S — Sélection et évaluation** | Choisir les réglages sur la validation, comparer la stabilité par validation croisée répétée, puis mesurer une seule fois les performances finales sur le test indépendant. Examiner aussi le seuil, la calibration et l'importance des variables. |

Ce cadre suit les étapes CRISP-DM (compréhension, données, préparation, modélisation, évaluation et perspectives de déploiement), tout en rendant explicites les contrôles anti-fuite et les limites expérimentales. Les méthodes ML complémentaires mises en œuvre sont la validation croisée stratifiée répétée, la recherche aléatoire d'hyperparamètres et la conception d'expériences Taguchi (L9 descriptif, L27 complémentaire). ARES sert de fil conducteur au projet, pas de remplacement de ces méthodes reconnues.

Les métriques comprennent l'accuracy, la précision, le rappel et le F1 de la classe maligne, ainsi que l'aire sous la courbe ROC (ROC-AUC). Les analyses tiennent également compte des faux négatifs, de la variabilité entre graines et des comparaisons appariées. Les résultats publiés dans l'article de référence sont distingués des résultats produits par cette implémentation.

### Interprétation et robustesse au-delà de l'accuracy

- Le seuil de décision peut être choisi sur la validation pour viser un rappel de la classe maligne de 95 %, puis comparé au seuil conventionnel de 0,5 sur le test indépendant. Cette cible est pédagogique : elle ne constitue ni une garantie de sensibilité, ni une recommandation clinique.
- La courbe de calibration et le score de Brier complètent ROC-AUC : ils aident à examiner si les probabilités prédites correspondent aux fréquences observées. Le petit jeu de test rend cette lecture incertaine.
- L'importance par permutation mesure la baisse de ROC-AUC quand une variable est mélangée. C'est une explication globale descriptive, pas une causalité ou une sélection de variables ; les caractéristiques corrélées peuvent se partager l'importance.
- Toute amélioration de rappel doit être lue avec la variation de précision, de spécificité et du nombre de faux positifs. Le test n'est jamais utilisé pour choisir le modèle ou le seuil.

## Fichiers du projet

| Fichier | Description |
|---|---|
| [`Breast_Cancer_ANN_Taguchi_Project_FINAL.ipynb`](Breast_Cancer_ANN_Taguchi_Project_FINAL.ipynb) | Notebook source : démarche, code et analyses. |
| [`Breast_Cancer_ANN_Taguchi_Project_FINAL_executed.ipynb`](Breast_Cancer_ANN_Taguchi_Project_FINAL_executed.ipynb) | Version exécutée, avec sorties et visualisations enregistrées. |
| [`Pipeline ML.PNG`](Pipeline%20ML.PNG) | Illustration du pipeline du projet. |

Les rapports PDF et DOCX du projet ne sont pas inclus dans ce dépôt.

## Exécution

Ouvrir l'un des notebooks dans Jupyter ou Google Colab et exécuter les cellules dans l'ordre. Pour recalculer les expériences, modifier `RECOMPUTE` dans le notebook selon les indications qui y figurent. L'exécution complète peut prendre environ 10 à 15 minutes sur CPU.

Dépendances principales :

- Python
- TensorFlow / Keras
- NumPy et pandas
- scikit-learn
- Matplotlib et Seaborn
- SciPy

## Résultats et interprétation

Le notebook exécuté contient les métriques calculées, les matrices de confusion, les courbes ROC et les analyses de stabilité. La Baseline obtient, sur son évaluation du test à la graine 42, une accuracy de **97,67 %** et détecte **31 des 32** cas malins du test. Ce chiffre décrit cette configuration et cette graine ; il ne suffit pas à démontrer qu'un modèle est supérieur aux autres. Le notebook détaille les comparaisons répétées et leurs limites.

## Référence

Rahman et al. (2021). *PeerJ Computer Science*, 7:e344. Article de référence étudié dans le projet.

Jeu de données : *Wisconsin Diagnostic Breast Cancer* (WDBC), UCI Machine Learning Repository.

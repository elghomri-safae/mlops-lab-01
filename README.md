# MLOps Lab 3 - Versionnement des données et pipelines ML avec DVC

## Présentation

Ce projet met en place un pipeline MLOps pour la prédiction du churn client. Il utilise Python, Scikit-learn et DVC pour organiser les différentes étapes du traitement des données et de l'entraînement du modèle.

## Structure du pipeline

Le pipeline DVC contient quatre étapes :

1. **Generate** : génération du jeu de données brut.
2. **Prepare** : préparation et traitement des données.
3. **Train** : entraînement du modèle de Machine Learning.
4. **Evaluate** : évaluation du modèle avec le F1-score.

## Technologies utilisées

- Python
- Pandas et NumPy
- Scikit-learn
- DVC
- Git et GitHub
- FastAPI

## Installation

Cloner le dépôt :

```bash
git clone https://github.com/elghomri-safae/mlops-lab-01.git
cd mlops-lab-01
```

Créer et activer l'environnement virtuel :

```bash
python -m venv venv_mlops
source venv_mlops/Scripts/activate
```

Installer les dépendances :

```bash
pip install dvc pandas numpy scikit-learn joblib fastapi uvicorn
```

## Exécution du pipeline

Afficher le graphe du pipeline :

```bash
dvc dag
```

Exécuter les étapes du pipeline :

```bash
dvc repro
```

Les métriques d'évaluation sont générées dans `reports/metrics.json`.

## Objectif

L'objectif est de versionner le pipeline et de suivre les résultats des expériences ML grâce à DVC et Git.

## Test GitHub Actions

Cette modification permet de tester le workflow CI sur une branche feature.
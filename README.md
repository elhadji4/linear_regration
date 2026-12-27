# Prédiction du Prix des Maisons — Régression Linéaire

## Description

Ce projet utilise la régression linéaire pour prédire le prix de maisons en
fonction de leur surface. Il est implémenté en Python avec pandas, matplotlib
et scikit-learn.

## Fonctionnalités

- **Affichage des données** : visualisation de la relation entre la surface
  des maisons et leur prix sous forme de graphique (fonction `show_data`,
  à décommenter dans le script).
- **Préparation des données** : division du jeu de données en ensemble
  d'entraînement (75 %) et ensemble de test (25 %).
- **Entraînement du modèle** : régression linéaire (`LinearRegression` de
  scikit-learn) pour prédire les prix à partir de la surface.
- **Évaluation du modèle** : calcul du RMSE (Root Mean Square Error) et
  visualisation des prédictions par rapport aux valeurs réelles.

## Installation

Prérequis : Python 3.

```bash
pip install -r requirements.txt
```

## Utilisation

Le fichier de données `prix_maisons.csv` (surface et prix des maisons) doit
se trouver dans le même répertoire que le script.

```bash
python main.py
```

Le script exécute l'ensemble du pipeline : chargement des données,
préparation (split 75/25), entraînement du modèle, calcul du RMSE (affiché
dans le terminal) et affichage du graphique comparant valeurs réelles (bleu)
et prédictions (rouge) sur les données de test.

## Structure du projet

```
/linear_regration
  ├── main.py              # Code Python principal
  ├── prix_maisons.csv     # Fichier de données (surface, prix)
  ├── requirements.txt
  └── README.md
```

## Technologies

- Python 3
- pandas, matplotlib, scikit-learn

## Auteur

elhadji4

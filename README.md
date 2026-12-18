# Prédiction du trafic urbain et détection de la congestion avec PySpark

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/saif29057/urban-traffic-pyspark/blob/main/simple_project_fr.ipynb)

**Question :** peut-on prédire le nombre de véhicules de l'heure suivante, et dire si la route sera chargée ?

## Données

*Metro Interstate Traffic Volume* ([UCI 492](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume)) : mesures horaires du trafic sur l'autoroute I-94 (Minneapolis – Saint Paul), de 2012 à 2018, avec la météo.

Le fichier est dans `data/raw/Metro_Interstate_Traffic_Volume.csv`. Sur Colab, le notebook le télécharge automatiquement depuis ce dépôt.

## Étapes

1. Démarrer Spark
2. Charger et nettoyer les données (doublons, capteurs défectueux)
3. Explorer le trafic par heure (semaine / week-end)
4. Créer les variables : volume 1 h avant et 1 semaine avant
5. Prédire le volume avec Spark ML (régression linéaire, forêt aléatoire)
6. Détecter la congestion (Faible / Moyen / Élevé)
7. Traiter les données en flux avec Structured Streaming

## Résultats (test sur 2018)

| Modèle | MAE | RMSE | R² |
|---|---|---|---|
| Semaine précédente (référence) | 338,6 | 647,4 | 0,892 |
| Régression linéaire | 346,3 | 510,1 | 0,933 |
| **Forêt aléatoire** | **180,2** | **275,7** | **0,980** |

Niveau de congestion correct dans **92,7 %** des heures.

## Lancer le projet

**Sur Google Colab :** cliquer sur le badge ci-dessus, puis *Exécution → Tout exécuter*. PySpark s'installe automatiquement.

**En local :**

```bash
pip install -r requirements.txt
jupyter notebook simple_project_fr.ipynb
```

Java 11 ou 17 est nécessaire pour Spark.

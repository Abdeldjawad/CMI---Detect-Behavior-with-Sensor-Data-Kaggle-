# CMI - Detect Behavior with Sensor Data

##  Description du projet
Ce projet a été réalisé dans le cadre d’une compétition Kaggle : CMI - Detect Behavior with Sensor Data
L’objectif de ce projet est de prédire le geste effectué par une personne en fonction des données enregistrées par les différents capteurs pour identifier des personnes malades de troubles psychiques.
Les capteurs présents sont les suivants :
- 1x Inertial Measurement Unit
- 5x Thermopile Sensor
- 5x Time-of-Flight Sensor
Il s'agit d'un problème de classification multi-classes (18 classes différentes qui représentent des gestes)

---

##  Données
- Jeu de données brut avec 336 features
- Chaque séquence d'enregistrement du geste est répartie sur plusieurs ligne et les séquences n'ont pas la même longueur.
- L'une des difficultés de ce projet était la partie feature engineering. En effet, n'étant pas un expert en électronique et en capteurs de mouvement et de température, je n'ai pas pu effectuer un feature
- engineering de qualtié. Par ailleurs, le modèle jouait un grand rôle dans la prédiction de ces classes.
---

##  Approche

### 1. Analyse exploratoire (EDA)
- Calcul du **taux de valeurs manquantes**, il n'y avait pratiquement aucune valeur manquante 
- Analyse de la **distribution du target**  
- Répartition des classes plutôt désiquilibrée pour certaine classes (ce qui peut poser problème pour l'entraînement)
- Visualisation des données enregistrées par les capteurs (transformation logarithmique pour lisser les enregistrements ?)

### 2. Feature Engineering
- Imputation des valeurs manquantes par **-1** étant donnée que ce nombre représente une erreur de communication entre les capteurs  
- Encodage des variables non numériques
- Utilisation de features spatiales données par un des autres compétiteurs sur kaggle, ce qui m'a permit d'avoir des features pertinentes venant d'un expert dans le domaine.
- Pour éviter que le modèle ne fasse du surapprentissage, j'ai augmenté le jeu de données en créeant des séquences synthétiques (certaines avec un bruit gaussien et certaines avec une longueur plus longue ou plus courte pour simuler un changement)
  Cela a permis de faire passer le score de leaderboard de 0.69 à 0.75


### 3. Modélisation
- Modèle choisi : **LSTM + GRU + CNN + LGBM**  
  - Dans un premier temps, j'ai essayé d'entraîner un modèle lgbm en faisant une aggrégation en fonction de l'ID de séquence. Les résultats n'étaient pas très prometteurs, ce qui est compréhensible (0.68 de score leaderboard)
  - J'ai ensuite décidé d'utiliser un modèle capable de traiter des séquences avec des longueurs variables, une LSTM. J'ai donc conçu un modèle basique à l'aide de Pytorch avec 2 couches de 128 neurones.
  - Pour l'entraînement, j'ai entraîné un modèle à l'aide des features concernant le capteur IMU seulement et un autre modèle avec toutes les autres features étant donné que la moitié du jeux de données de test ne contient que le capteur IMU.
  - Utilisation de cross validation (stratified k fold) pour simuler le désiquilibre de certaines classes
  - En réalisant un ensemble entre ces 2 modèles, j'ai réussi à obtenir des résultats satisfaisants.
---

##  Résultats
- **Score Kaggle (Leaderboard public) : 0.78**  
- Le modèle a montré de bonnes performances malgré beaucoup de valeurs manquantes et des données
  un peu asymétriques.

---


---

# 👥 HR Dashboard - Analyse des Ressources Humaines avec Power BI

## 📖 Présentation

Ce projet présente la réalisation d'un tableau de bord RH développé avec Power BI afin d'aider les responsables des ressources humaines et les managers à piloter les principaux indicateurs sociaux de l'entreprise.

L'objectif est de centraliser les données RH, faciliter leur analyse et fournir une vision claire de la population de l'entreprise grâce à des indicateurs dynamiques et interactifs.

Le projet a été développé au format **PBIP (Power BI Project)** permettant un versioning efficace avec GitHub et une meilleure gestion des développements Power BI. 【1-4d662e】

---

## 🎯 Objectifs du Projet

Le tableau de bord permet notamment :

- Suivre les effectifs de l'entreprise
- Analyser la répartition des collaborateurs
- Mesurer le turnover
- Analyser l'absentéisme
- Identifier les tendances RH
- Faciliter la prise de décision des responsables RH
- Disposer d'indicateurs sociaux fiables et actualisés

---

## 🏛️ Architecture

```text
Sources RH
     │
     ▼
Préparation des données
     │
     ▼
Modèle sémantique Power BI
     │
     ▼
Mesures DAX
     │
     ▼
Tableaux de bord RH
```

---

## 📂 Structure du Projet

```text
RH_Power_BI
│
├── Sources/
│   └── Données RH
│
├── HR Dashboard.SemanticModel/
│   ├── Tables
│   ├── Relations
│   ├── Mesures DAX
│   └── Modèle sémantique
│
├── HR Dashboard.Report/
│   ├── Pages du rapport
│   ├── Visuels
│   └── KPIs RH
│
└── HR Dashboard.pbip
```

Le dépôt contient les données sources, le modèle sémantique Power BI ainsi que les rapports du tableau de bord RH. 【1-4d662e】

---

## 📊 Indicateurs RH

### 👥 Effectifs

- Nombre de collaborateurs
- Répartition par département
- Répartition par service
- Répartition par poste
- Répartition géographique

### 📈 Recrutement

- Nombre d'embauches
- Évolution des recrutements
- Répartition des nouvelles recrues
- Analyse des mouvements du personnel

### 🔄 Turnover

- Taux de rotation du personnel
- Départs volontaires
- Départs involontaires
- Analyse des tendances

### 🏖️ Absentéisme

- Taux d'absentéisme
- Nombre de jours d'absence
- Répartition des absences
- Analyse par service

### 💰 Masse salariale

- Évolution de la masse salariale
- Coût moyen par collaborateur
- Répartition des rémunérations

### 📚 Formation

- Nombre de formations suivies
- Heures de formation
- Répartition par département
- Suivi des compétences

---

## 📈 Fonctionnalités du Dashboard

### Navigation Interactive

- Filtres dynamiques
- Segments temporels
- Analyse multi-critères
- Drill-down
- Cross-filtering

### Visualisations

- KPIs RH
- Cartes de synthèse
- Histogrammes
- Courbes d'évolution
- Graphiques de répartition
- Tableaux analytiques

### Analyse

- Comparaison des périodes
- Tendances RH
- Détection des écarts
- Pilotage des indicateurs sociaux

---

## 🧮 Modélisation Power BI

Le modèle suit les bonnes pratiques de la Business Intelligence :

### Modèle Étoile

- Tables de dimensions
- Tables de faits
- Relations optimisées

### Mesures DAX

- Calculs RH avancés
- Indicateurs temporels
- Ratios de performance
- Mesures de comparaison

### Optimisation

- Performance des rapports
- Réduction des temps de calcul
- Navigation fluide

---

## 🛠️ Technologies Utilisées

- Power BI Desktop
- DAX
- Power Query
- PBIP (Power BI Project)
- GitHub
- Modélisation décisionnelle

---

## 🚀 Installation

### Cloner le dépôt

```bash
git clone https://github.com/Manu-RMT/RH_Power_BI.git
```

### Ouvrir le projet

```text
HR Dashboard.pbip
```

### Actualiser les données

1. Vérifier les connexions de données
2. Actualiser le modèle
3. Consulter les tableaux de bord

---

## 🎯 Compétences Mises en Œuvre

✅ Data Visualization

✅ Modélisation Power BI

✅ DAX avancé

✅ Power Query

✅ Conception de KPIs RH

✅ Analyse des données RH

✅ Reporting décisionnel

✅ Gestion de projet PBIP

✅ Versioning Git/GitHub

---

## 📋 Cas d'Usage

Cette solution permet :

- Le pilotage des ressources humaines
- Le suivi des effectifs
- L'analyse de l'absentéisme
- L'analyse du turnover
- Le reporting social
- L'aide à la décision RH

---

## 👨‍💻 Auteur

**Manuel RAMANITRA**

Data Analyst | BI Developer | Power BI

GitHub : https://github.com/Manu-RMT

---

## 📄 Licence

Projet réalisé dans un contexte d'apprentissage et de démonstration des compétences en Business Intelligence, Data Analytics et Ressources Humaines.

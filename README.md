# cfa_projet_13

# Projet 13 – Fiabiliser une analyse existante grâce à l'IA

> Améliorer un notebook d'analyse existant (P6 – BottleNeck) en utilisant l'IA comme levier de diagnostic, de correction et d'automatisation de la validation des données.

**Date :** mai 2026

---

## Contexte

Le notebook du projet 6 (BottleNeck) fonctionnait, mais il reposait sur des données jamais contrôlées de façon systématique. Il contenait des anomalies non détectées qui pouvaient fausser les résultats de l'analyse.

L'objectif de ce projet : reprendre ce notebook avec un regard critique, utiliser l'IA pour accélérer le diagnostic, puis **industrialiser le contrôle qualité** pour que ces erreurs ne puissent plus passer inaperçues.

## Objectifs

1. Auditer le notebook d'origine et identifier les anomalies de données.
2. Corriger ces anomalies et documenter chaque correction.
3. Comparer deux outils de data quality en Python : **Pandera** et **Great Expectations**.
4. Intégrer des règles de validation automatiques dans le notebook.
5. Formaliser une méthode de travail reproductible pour utiliser l'IA dans un workflow data analyst.

---

## Démarche

### 1. Audit du notebook d'origine
Revue complète du notebook P6 assistée par l'IA : lecture du code, des transformations et des sorties pour repérer les incohérences.

### 2. Anomalies identifiées et corrigées

| Anomalie | Risque pour l'analyse | Traitement |
|---|---|---|
| Prix négatifs | Chiffre d'affaires et marges faussés | Détection, isolement et correction |
| Stocks négatifs | Indicateurs de stock et de rotation incohérents | Détection et règle de validation |
| Doublons | Double comptage des ventes / produits | Identification et dédoublonnage |
| Colonnes redondantes | Dataset alourdi, risque de confusion | Suppression après vérification |

### 3. Backlog d'amélioration
Chaque anomalie et chaque amélioration a été tracée dans un backlog (Excel) : description, priorité, statut. Le travail a ainsi été piloté comme un vrai projet et pas comme une suite de corrections ponctuelles.

### 4. Comparatif Pandera vs Great Expectations
Comparaison des deux outils, réalisée avec l'aide de l'IA puis vérifiée, sur des critères concrets : facilité de prise en main, intégration dans un notebook pandas, lisibilité des règles, richesse des rapports, adaptation à la taille du projet.

### 5. Validation automatisée
Ajout de règles de validation directement dans le notebook amélioré. Les données sont contrôlées à chaque exécution, et une anomalie bloque le traitement au lieu de se propager dans les résultats.

---

## Méthodologie IA

L'IA a servi d'**assistant de diagnostic**, pas de pilote automatique :

- **Usage :** relecture de code, détection d'anomalies, suggestions de règles de validation, aide au comparatif d'outils.
- **Esprit critique :** chaque suggestion a été vérifiée sur les données avant d'être appliquée. Les propositions incorrectes ou hors sujet ont été écartées.
- **Traçabilité :** toutes les modifications sont documentées dans le backlog et dans la synthèse des améliorations.

Ce que montre ce projet : l'IA accélère le diagnostic, mais c'est le data analyst qui valide, arbitre et reste responsable du résultat.

---

## Livrables

| Livrable | Description |
|---|---|
| `notebook_P6_origine.ipynb` | Notebook BottleNeck avant amélioration |
| `notebook_P6_ameliore.ipynb` | Notebook corrigé avec validation automatisée |
| `backlog.xlsx` | Suivi des anomalies et des améliorations |
| `comparatif_pandera_great_expectations` | Analyse comparative des deux outils |
| `synthese_ameliorations` | Synthèse des corrections et de leur impact |

---

## Outils & compétences

**Outils :** Python (pandas, Pandera / Great Expectations), Jupyter, VSCode, Excel, GitHub, IA générative

**Hard skills**
- Audit et fiabilisation d'un notebook existant
- Détection et correction d'anomalies de données (valeurs négatives, doublons, redondances)
- Mise en place de contrôles de data quality automatisés
- Benchmark d'outils techniques
- Intégration de l'IA dans un workflow data

**Soft skills**
- Esprit critique face aux suggestions de l'IA
- Diagnostic technique
- Pilotage par backlog

---

*Projet réalisé dans le cadre de la formation 
**Data Analyst** au **CFA Orange***

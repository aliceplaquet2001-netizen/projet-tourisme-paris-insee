# Projet Tourisme Paris – INSEE 2019-2025

Analyse des tendances des arrivées hôtelières des touristes résidents à Paris  
Données officielles INSEE (série 010598704)

## Objectif
Identifier les patterns saisonniers et l'évolution annuelle des arrivées pour repérer :
- les pics et périodes creuses
- l'impact de la pandémie COVID-19
- la reprise post-pandémie et l'effet des JO Paris 2024

## Données
- Source : INSEE – Arrivées dans l'hôtellerie – Résidents – Paris  
- Période : 2019 à 2025 (valeurs provisoires pour fin 2025)

## Outils utilisés
- Python  
- Pandas (nettoyage, groupby, calculs)  
- Matplotlib (visualisation)

## Résultats clés
- **Pic saisonnier** : Novembre (~700–755 milliers en moyenne)  
  → fêtes de fin d'année, événements culturels, voyages d'affaires  
- **Basse saison** : Août (~400–478 milliers)  
  → vacances des Parisiens ailleurs  
- **Évolution annuelle** :  
  - Stabilité ~580–600k avant 2020  
  - Chute drastique en 2020 (~300–350k moyen mensuel – impact COVID)  
  - Rebond marqué en 2025 (~620–630k moyen mensuel – post-pandémie + JO 2024)

## Visualisation principale

![Évolution moyenne annuelle des arrivées hôtelières – Paris (résidents)](portfolio%20python%20evolution%20annuelle%20hotel%20.png)

*Source : INSEE série 010598704 – Traitement Python / Pandas / Matplotlib – Alice Plaquet 2026*

## Insights / valeur ajoutée
- Opportunités de promotions ciblées en juillet-août (basse saison)  
- Renforcement des équipes et capacités en octobre-décembre (haute saison)  
- Forte reprise du tourisme domestique confirmée en 2025 (effet JO Paris 2024)

## Portfolio
Ce projet fait partie de mon portfolio Data Analyst (certification Google Data Analyst en cours)  

## Code source
Le script complet est dans ce repository → `tourisme_paris_simple.py`

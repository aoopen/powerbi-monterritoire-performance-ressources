# 📊 MonTerritoire — Tableau de bord de la performance et des ressources

![Aperçu du tableau de bord MonTerritoire](images/01-vue-nationale.png)

## 🎯 Contexte et objectifs du projet
**MonTerritoire** est un rapport décisionnel conçu sous **Power BI** permettant de piloter l'activité opérationnelle, l'atteinte des objectifs, la charge de travail et les indicateurs RH à travers différentes régions et équipes (Instruction, Accueil, Contrôle).

Ce projet vise à offrir aux décideurs et managers territoriaux une vision consolidée et interactive pour :
- Suivre l'évolution globale des volumes traités et la productivité horaire ;
- Comparer les performances réelles aux objectifs fixés par pôle et par région ;
- Identifier les déséquilibres de charge de travail, l'absentéisme et les heures supplémentaires ;
- Analyser l'engagement, la satisfaction interne et l'effort de formation des collaborateurs.

---

## 📑 Structure du rapport (4 pages)

1. **Vue nationale** (`images/01-vue-nationale.png`)
   - **KPIs clés :** Volume total traité (`4M`), Productivité horaire (`2,57`), Nombre d'opérations (`107,53K`), Qualité moyenne, Satisfaction moyenne (`3,77`) et Durée moyenne (`88,97`).
   - **Analyses :** Évolution mensuelle de l'activité et répartition géographique des volumes par région (Île-de-France, Auvergne-Rhône-Alpes, PACA, etc.).

2. **Performance & objectifs** (`images/02-performance-objectifs.png`)
   - **KPIs clés :** Objectif volume (`3M`) et Écart à l'objectif (`+763,79K`).
   - **Analyses :** Volume par type d'équipe (*Instruction*, *Accueil*, *Contrôle*), comparaison *Volume total vs Objectif*, corrélation *Qualité vs Heures disponibles* et classement de la productivité par région.

3. **Ressources & charge** (`images/03-ressources-charge.png`)
   - **KPIs clés :** Effectif global (`20K`), Heures disponibles (`6,37M`), Heures travaillées (`5,26M`), Heures supplémentaires (`44,04K`), Absentéisme moyen et Charge de travail (`877,24K`).
   - **Analyses :** Identification des équipes locales les plus sollicitées en termes d'absentéisme, de charge de travail et d'heures travaillées.

4. **Analyse RH / Collaborateurs** (`images/04-analyse-rh.png`)
   - **KPIs clés :** Satisfaction interne (`6,59`), Engagement moyen (`0,61`), Ancienneté moyenne (`6,85`), Nombre de collaborateurs (`980`) et Nombre de formations (`576`).
   - **Analyses :** Classement de la satisfaction et volume d'heures supplémentaires par équipe territoriale.

---

## 🛠️ Compétences et techniques mises en œuvre

- **Power Query (ETL) :** Nettoyage des données, standardisation des libellés d'équipes et de régions, traitement des valeurs nulles et typage des colonnes.
- **Modélisation des données :** Structuration en modèle relationnel (tables de faits d'activité/temps/RH reliées aux dimensions Territoires, Équipes et Calendrier).
- **Mesures DAX :**
  - Calculs d'agrégation et ratios métier (*Productivité horaire*, *Écart objectif*, *Taux d'absentéisme*) ;
  - Fonctions de filtrage et contexte d'évaluation (`CALCULATE`, `DIVIDE`, `SUMX`, `AVERAGE`) ;
  - Analyses temporelles pour le suivi mensuel de l'activité.
- **Data Visualization & UX :** Navigation inter-pages par boutons personnalisés, hiérarchisation de l'information (cartes KPI en en-tête, graphiques détaillés en corps de page) et charte graphique harmonisée.

---

## 📂 Architecture du dépôt

```text
├── data/                         # Jeu de données d'exemple (anonymisé / TP)
├── images/                       # Captures d'écran haute résolution des 4 pages
│   ├── 01-vue-nationale.png
│   ├── 02-performance-objectifs.png
│   ├── 03-ressources-charge.png
│   └── 04-analyse-rh.png
├── MonTerritoire.pbix            # Fichier projet Power BI Desktop
└── README.md                     # Documentation du projet
```

---

## 🚀 Comment utiliser ce projet ?

1. Cloner ou télécharger ce dépôt :
   ```bash
   git clone https://github.com/votre-utilisateur/powerbi-monterritoire.git
   ```
2. Ouvrir le fichier `MonTerritoire.pbix` avec **Power BI Desktop** (version récente recommandée).
3. Si nécessaire, mettre à jour le chemin de la source de données via **Transformer les données > Paramètres de la source de données** en pointant vers le dossier `data/`.

---

## 💡 Principaux enseignements métier
- **Concentration de l'activité :** Le pôle *Instruction* génère la majorité des volumes traités et dépasse globalement l'objectif fixé, porté notamment par l'Île-de-France et les grandes régions métropolitaines.
- **Points de vigilance RH :** Certaines équipes locales présentent simultanément un volume élevé d'heures supplémentaires et une tension sur la charge de travail, justifiant un rééquilibrage des ressources ou un plan de formation ciblé.

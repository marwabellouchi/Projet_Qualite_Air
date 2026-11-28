![Analyse de la Qualité de l'Air en Inde (CPCB)](assets/banner_aqi_india.png)

# Analyse de la Qualité de l'Air en Inde — Données CPCB

Projet de **Data Analytics** réalisé sous **Python 3.13** dans **VS Code** portant sur l'extraction, le nettoyage, l'analyse statistique et la visualisation des relevés de qualité de l'air (**AQI**) du **Central Pollution Control Board (CPCB)** en Inde (relevés du **20/11/2023 à 12h00**).

---

## Vue d'Ensemble & Chiffres Clés

| Indicateur | Valeur Clé | Lecture Analytique |
| :--- | :---: | :--- |
| **Stations analysées** | **492** | **454** stations actives avec AQI calculé (38 stations sans AQI global) |
| **AQI moyen global** | **161,56** | Médiane à **137,00**, minimum à **15,00** et maximum à **419,00** |
| **Écart-type de l'AQI** | **99,43** | Forte dispersion entre les régions du nord et le reste du pays |
| **État le plus touché** | **Delhi (343,24)** | Suivi par Haryana (**251,20**), Rajasthan (**242,05**) et Punjab (**218,50**) |
| **Polluants dominants** | **PM2.5 & PM10** | Prédominants dans **94,0 %** des stations actives (427 / 454 stations) |

---

## Pipeline de Traitement des Données

Le traitement des données suit un flux structuré en quatre étapes, depuis l'arbre XML hiérarchique du CPCB jusqu'aux tableaux synthétiques, cartes et visualisations :

![Pipeline de Traitement des Données](assets/pipeline_data_flow.png)

1. **Parsing XML (`xml.etree.ElementTree`)** : parcours de la structure hiérarchique (`AqIndex` → `Country` → `State` → `City` → `Station` → `Pollutant_Index` & `Air_Quality_Index`) afin d'extraire **492 stations** et **30 variables**.
2. **Nettoyage & Gestion des Valeurs Manquantes (`Pandas` / `NumPy`)** : uniformisation des chaînes manquantes (`NA`, `na`, `N/A`, chaînes vides) en `np.nan` afin d'éviter tout biais statistique. Les taux de complétude les plus faibles concernent **NH3** (393/492 stations renseignées, soit **79,9 %**) et **SO2** (431/492, soit **87,6 %**).
3. **Typage & Agrégation** : conversion des coordonnées géographiques, de l'AQI et des bornes `Min` / `Avg` / `Max` en valeurs numériques flottantes, puis calcul des agrégats régionaux et par polluant.
4. **Restitution & Livrables** : production des fichiers nettoyés (`aqi_nettoye.csv`, `resume_par_etat.csv`), des graphiques et de la carte, du notebook (`analyse_air_quality.ipynb`), du rapport et de la présentation.

---

## Principaux Résultats directement sur GitHub

### 1. Disparités Régionales : Top 10 des États / Territoires par AQI Moyen
Les relevés mettent en évidence une concentration marquée des niveaux d'AQI élevés dans le **nord et le nord-ouest de l'Inde** (bassin de Delhi-NCR et plaine indo-gangétique), contrastant avec des niveaux plus modérés dans d'autres régions comme le Maharashtra (**126,47**).

![Top 10 des États par AQI Moyen](assets/top10_etats_aqi.png)

* **Delhi** arrive en tête avec un **AQI moyen de 343,24** sur 38 stations actives (pic maximal à **416,0**).
* **Haryana** (**251,20** sur 30 stations), **Rajasthan** (**242,05** sur 40 stations, pic à **419,0**) et **Punjab** (**218,50** sur 8 stations) dépassent tous une moyenne de **200**.
* **Uttar Pradesh** (**190,58** sur 52 stations) et **Bihar** (**183,17** sur 29 stations) affichent également des moyennes élevées avec un maillage dense de stations.

### 2. Répartition Spatiale Indicative sur le Territoire Indien
La carte ci-dessous illustre la répartition géographique indicative des moyennes d'AQI selon les grandes zones / États représentés dans le jeu de données CPCB :

![Répartition Spatiale Indicative de l'AQI en Inde](assets/carte_aqi_inde.png)

### 3. Polluants Prédominants (Paramètre Déterminant l'AQI)
Selon la règle du CPCB, l'AQI d'une station correspond au sous-indice le plus élevé parmi les polluants relevés. Les particules en suspension concentrent la quasi-totalité des situations critiques :

![Répartition des Stations selon le Paramètre Prédominant](assets/polluants_predominants.png)

* **PM2.5** est le paramètre prédominant dans **244 stations** (**49,6 %** des 492 stations ; **53,7 %** des 454 stations avec AQI valide), avec un sous-indice moyen global de **151,85**.
* **PM10** domine dans **183 stations** (**37,2 %** du total ; **40,3 %** des stations valides), avec une moyenne de **132,36**.
* **Les polluants gazeux** (**CO** : 13 stations, **OZONE** : 7 stations, **SO2** : 4 stations, **NO2** : 3 stations) n'apparaissent prédominants que dans des cas plus ponctuels.

---

## Limites & Recommandations

* **Limites** : instantanéité du relevé horaire (20/11/2023 à 12h00, période propice aux pics saisonniers), inégalité du nombre de stations selon les États et présence de capteurs inactifs (`NaN`).
* **Recommandations** : prioriser la réduction des émissions de **PM2.5** et **PM10**, renforcer les dispositifs de veille dans le nord-ouest (Delhi, Haryana, Rajasthan, Punjab) et améliorer la disponibilité continue des capteurs (notamment sur NH3 et SO2).

---

## Structure du Dépôt

* `analyse_air_quality.ipynb` : notebook Jupyter complet (extraction XML, nettoyage, statistiques, graphiques et carte).
* `data_aqi_cpcb.xml` : fichier source XML brut issu du CPCB.
* `aqi_nettoye.csv` : jeu de données tabulaire nettoyé et typé.
* `resume_par_etat.csv` : synthèse statistique agrégée par État / territoire.
* `Rapport_Qualite_Air_Inde-v2.docx.pdf` : rapport détaillé de l'étude.
* `Suivi et Analyse de la Qualité de l'Air en Inde.pptx` : support de présentation du projet.
* `assets/` : bannière, schéma du pipeline, graphiques et carte intégrés dans ce `README.md`.

---

## Auteur
**Marwa Bellouchi** — Projet Data Analytics (Python / VS Code / GitHub)

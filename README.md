# Analyse de la Qualité de l'Air en Inde (Données CPCB)

Projet de Data Analytics réalisé sous **Python** dans **VS Code** portant sur l'extraction, le nettoyage, l'analyse statistique et la visualisation des relevés de qualité de l'air (AQI) du **Central Pollution Control Board (CPCB)** en Inde (20/11/2023).

## Contenu du dépôt
- `analyse_air_quality.ipynb` : notebook Jupyter contenant le parsing XML, le nettoyage des données, les statistiques descriptives et la génération des graphiques.
- `data_aqi_cpcb.xml` : fichier source brut au format XML (492 stations).
- `aqi_nettoye.csv` : jeu de données nettoyé et typé prêt pour l'analyse.
- `resume_par_etat.csv` : synthèse agrégée par État / territoire.
- `Rapport_Qualite_Air_Inde-v7.docx` : rapport d'analyse complet et mis en page.
- `Suivi et Analyse de la Qualité de l'Air en Inde.pptx` : présentation synthétique du projet.

## Chiffres clés
- **Stations analysées :** 492 stations au total (dont **454** avec un indice AQI calculé).
- **AQI moyen global :** **161,56** (médiane : **137,00**, étendue : de **15,00** à **419,00**).
- **États les plus touchés (AQI moyen) :** Delhi (**343,24**), Haryana (**251,20**), Rajasthan (**242,05**), Punjab (**218,50**), Uttar Pradesh (**190,58**).
- **Polluants prédominants :** **PM2.5** (244 stations) et **PM10** (183 stations) dominent dans **94,0 %** des stations actives.

## Auteur
Marwa Bellouchi

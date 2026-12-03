# Produit de données « trajets quotidiens »

Chaîne du TP5 (Big Data et IA, UIR, 2026/2027) : bronze (MinIO) → Silver (Spark) → Gold (dbt sur Trino), orchestrée par Airflow, exposée par Superset, surveillée par Grafana.

## Ce que le produit livre
- **`lake.gold.trajets_jour`** : une ligne par journée, ville et type de route (grain unique, contrat dbt v1) : `nb_trajets`, `nb_voitures`, `km`, `litres`, `conso_l100`, région.
- **`lake.gold.conso_modeles`** : consommation réelle par modèle de voiture comparée à la consommation annoncée (`ecart_pct`).
- **Export partenaire** : `s3://lakehouse/exports/trajets_jour/<jour>.csv`, produit par le DAG `export_trajets` à chaque mise à jour de l'Asset Gold.

## Consommateurs
- Direction des opérations : tableau de bord Superset « Trajets : suivi quotidien ».
- Responsables régionaux : le même tableau de bord, restreint à leur région par une règle RLS (exemple : `resp_fes`).
- Partenaire externe : le fichier CSV quotidien.
- Équipe d'exploitation : Superset « Chaîne trajets : supervision » et Grafana « Chaîne trajets : exploitation », avec l'alerte « Chaîne trajets en échec ».

## Définition des indicateurs
| Indicateur | Définition |
|---|---|
| Trajets | `SUM(nb_trajets)` : trajets valides de Silver (distance > 0, carburant renseigné, sans doublon) |
| Kilomètres | `SUM(km)` |
| Consommation réelle | `SUM(litres) * 100 / SUM(km)`, en l/100 km : un ratio des sommes, jamais une moyenne de ratios |
| Taux de rejet | rejets / (valides + rejets) de la journée Silver ; seuil bloquant `seuil_rejet` = 5 % |
| Écart à la conso annoncée | (conso réelle − conso annoncée) / conso annoncée, en % |

## Fraîcheur promise
Le DAG `trajets_quotidien` tourne chaque nuit à 00:00 UTC pour la veille. Gold est à jour avant 01:00 UTC. Au-delà de **26 h** sans `publier` réussi, la fraîcheur est rouge dans Grafana. Les tests dbt bloquent la publication d'un chiffre faux : en cas d'échec, Gold garde la veille.

## Qualité
Tests dbt : unicité du grain, non-nullité, relations au référentiel, contrat de colonnes, tests unitaires. La réconciliation avec les litres facturés tolère 2 % et reste en *warn*.

## Propriétaire
Direction des opérations (métier) ; équipe data (technique, `data-eng` dans Airflow). Contact : BOUAROUA Rania.

## Arborescence
`docker-compose.yml`, `airflow/` et `superset/` (Dockerfile), `trino/`, `spark/`, `jobs/` (JAR SilverTrajets), `dags/`, `dbt/trajets_gold/`, `superset/tableaux/` (export YAML), `alloy/config.alloy`, `grafana/` (sources provisionnées, tableau de bord et règle exportés).

Démarrage : `docker compose up -d`. Interfaces : Airflow 8082, Superset 8088, Grafana 3000, Trino 8080, MinIO 9011.

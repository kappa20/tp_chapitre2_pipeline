# Réponses aux questions — TP Chapitre 2

## Question 1 — En quoi ce pipeline est-il plus structuré qu'un notebook unique ?

Chaque étape est isolée dans un fichier distinct avec une responsabilité unique (ingestion, validation, transformation, tests). Cela permet de relancer, tester ou remplacer une étape sans impacter les autres. Un notebook mélange tout dans un flux séquentiel fragile, difficile à versionner et à reproduire.

## Question 2 — Quel est le rôle de Git dans ce projet ?

Git trace l'historique de chaque modification avec un message explicite. Il permet de revenir à un état antérieur, de collaborer sans écraser le travail de l'autre, et de déclencher automatiquement la CI à chaque push.

## Question 3 — Quel est le rôle de `requirements.txt` ?

Il gèle les versions exactes de toutes les dépendances (`pip freeze`). N'importe qui peut recréer un environnement identique avec `pip install -r requirements.txt`, ce qui garantit la reproductibilité du projet sur n'importe quelle machine.

## Question 4 — Pourquoi ajouter une étape `validate.py` ?

Pour détecter tôt les anomalies (colonnes manquantes, valeurs nulles) avant qu'elles ne corrompent les transformations dbt en aval. Mieux vaut une erreur explicite à l'ingestion qu'un résultat silencieusement faux dans les agrégats.

## Question 5 — Quel est le rôle de `dbt test` ?

`dbt test` exécute des assertions déclarées dans `schema.yml` directement sur les tables matérialisées. Ici il vérifie que `produit`, `quantite` et `categorie` ne contiennent pas de nulls — c'est un filet de sécurité après la transformation, complémentaire à la validation d'ingestion.

## Question 6 — Qu'apporte Dagster par rapport à une exécution manuelle ?

Dagster modélise explicitement les dépendances entre étapes (`test_data(transform(validate(ingest())))`), garantit leur ordre d'exécution, et offre une interface web pour visualiser les runs, les logs et les erreurs. Une exécution manuelle de scripts shell ne donne aucune visibilité ni gestion des échecs.

## Question 7 — Qu'apporte la CI ?

La CI (GitHub Actions) vérifie automatiquement à chaque push que le code est syntaxiquement valide et que les dépendances s'installent correctement. Elle empêche d'intégrer du code cassé sur la branche principale sans intervention humaine, et constitue un filet de sécurité collectif.

## Question 8 — Que manque-t-il encore pour un pipeline pleinement industrialisé ?

- **Scheduling** : déclenchement automatique sur cron ou événement source
- **Alerting** : notification en cas d'échec (email, Slack, PagerDuty)
- **Observabilité** : métriques de qualité des données, lignage, tableaux de bord
- **Gestion des secrets** : aucune credential en clair dans le code ou les fichiers de config
- **Tests d'intégration** : vérifier le pipeline de bout en bout avec des données de test dédiées
- **Environnements séparés** : dev / staging / prod avec des bases de données distinctes
- **Stratégie de rollback** : pouvoir revenir à un état stable en cas de régression sur les données

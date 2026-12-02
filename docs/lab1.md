`requirements.txt` est copié et installé avant le code : après modification du code, l'installation des dépendances reste en cache.
La base `python:3.12-slim` et `.dockerignore` limitent l'image et le contexte ; tailles mesurées : 2 178 024 575 octets pour l'image naïve reconstruite et 597 465 623 octets pour l'image finale.
L'utilisateur `app` (UID 1000) n'est pas root et peut écrire dans `output` ; `OUTPUT_DIR=/out` avec un volume conserve `stations.parquet` sur l'hôte.

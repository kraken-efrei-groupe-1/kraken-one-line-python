# Kraken one-line Python

Job Python de démonstration utilisant l'image de base Kraken. Le `Dockerfile` ne contient qu'une instruction `FROM`.

La PR vérifie les tests et construit l'image enfant avec le workflow partagé. Le déploiement après fusion nécessite le secret `KRAKEN_DEPLOY_KEY`.

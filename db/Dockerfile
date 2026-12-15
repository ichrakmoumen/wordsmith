# check=skip=SecretsUsedInArgOrEnv
FROM postgres:alpine
# Pas de mot de passe : on autorise toutes les connexions (simplification
# acceptée par l'énoncé ; à ne pas faire en production).
ENV POSTGRES_HOST_AUTH_METHOD=trust
# Les scripts de ce dossier sont exécutés au premier démarrage de la base.
COPY words.sql /docker-entrypoint-initdb.d/

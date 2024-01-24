# Basic Keycloak Setup

With docker, run an instance locally, that loads the realm at the start:

```
docker run --name keycloak_icrc -p 8080:8080 \
        -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin \
        -v /path/to/keycloak/data:/opt/keycloak/data/import \
        quay.io/keycloak/keycloak:latest \
        start-dev --import-realm
```

What this will do is spin up a dev environment with the keycloak docker image, that loads all data from /opt/keycloak/data/import automatically. Since you mount your local folder there, all files from your local folder will be imported at start.

Make sure, you change the path: `/path/to/keycloak/data` to a local path of your own where you place the files.

# Keycloak with SSL

If you need a keycloak with ssl support, you have to generate a self-signed certificate and configure keycloak accordingly.
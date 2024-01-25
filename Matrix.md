https://s3lph.me/ldap-to-oidc-migration-3-matrix.html

Default Synapse compose file:
https://github.com/element-hq/synapse/blob/594842cf7fe4cb3afde4c613345d96019e7006cb/contrib/docker/docker-compose.yml

# Steps to reproduce

- Create a folder with all the files for matrix, lets call it `matrix`
- Inside that folder create another folder called `files` which will be mounted as the data folder in the docker lateron which contains the configs, the certificates, etc.
- Matrix server is called synapse (technological term) or homeserver and each homeserver has a name that CANNOT be changed lateron.
  So if we develop locally, we need to make it something like `localhost:8008` (we will be using port 8008 in the example setup to not clash with other components)
- Ensure that in the files, the IP addresses are correctly setup. It uses the IPs of your local machine.
- We will configure synapse, so that it ignores all certificate checks. Obviously this is not to be used in production.
- For production use we will probably use ansible and a setup like https://github.com/spantaleev/matrix-docker-ansible-deploy. This requires a host setup and letsencrypt etc.    

## Setup Keycloak with SSL
See the Keycloak Wiki Page

## Generate a certificate for synapse

```
openssl req -newkey rsa:2048 -nodes \
  -keyout files/localhost:8008.tls.key -x509 -days 3650 -out files/localhost:8008.tls.crt
```

## Generate config for the homeserver
```
docker run -it --rm \
    -v /absolute/path/to/matrix/files:/data \
    -e SYNAPSE_SERVER_NAME=localhost:8008 \
    -e SYNAPSE_REPORT_STATS=no \
    matrixdotorg/synapse:latest generate
```

After generating to config, you need to fix the permissions, so that you can actually write your files.

## Adjust homeserver.yaml
```
# Configuration file for Synapse.
#
# This is a YAML file: see [1] for a quick introduction. Note in particular
# that *indentation is important*: all the elements of a list or dictionary
# should have the same indentation.
#
# [1] https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html
#
# For more information on how to configure Synapse, including a complete accounting of
# each option, go to docs/usage/configuration/config_documentation.md or
# https://element-hq.github.io/synapse/latest/usage/configuration/config_documentation.html
server_name: "localhost:8008"
pid_file: /data/homeserver.pid
listeners:
  - port: 8008
    tls: true
    type: http
    x_forwarded: true
    resources:
      - names: [client, federation]
        compress: false

# tls
tls_certificate_path: "/data/localhost:8008.tls.crt"
tls_private_key_path: "/data/localhost:8008.tls.key"

database:
#  name: sqlite3
#  args:
#    database: /data/homeserver.db
  name: psycopg2
  args:
    user: synapse
    password: xxx
    database: synapse
    host: db
    cp_min: 5
    cp_max: 10
log_config: "/data/localhost:8008.log.config"
media_store_path: /data/media_store
registration_shared_secret: "xxx"
report_stats: false
macaroon_secret_key: "xxx"
form_secret: "xxx"
signing_key_path: "/data/localhost:8008.signing.key"
trusted_key_servers:
  - server_name: "matrix.org"
enable_registration: true
# not recommended without captcha or email
enable_registration_without_verification: true

# oauth
oidc_providers:
  - idp_id: keycloak
    idp_name: "ICRC Keycloak"
    skip_verification: false
    # IP of the host, must be changed, if network changes
    issuer: "https://IP:8443/realms/Humanitarians"
    client_id: "synapse"
    client_secret: "xxx"
    scopes: ["openid", "profile"]
    user_mapping_provider:
      config:
        localpart_template: "{{ user.preferred_username }}"
        display_name_template: "{{ user.name }}"

use_insecure_ssl_client_just_for_testing_do_not_use: true
```

## Adjust element-config.yaml
```
{
    "default_server_name": "localhost:8008",
    "default_server_config": {
        "m.homeserver": {
            "base_url": "https://localhost:8008",
            "server_name": "localhost:8008"
        },
        "m.identity_server": {
            "base_url": "https://vector.im"
        }
    },
    "brand": "Element",
    "integrations_ui_url": "https://scalar.vector.im/",
    "integrations_rest_url": "https://scalar.vector.im/api",
    "integrations_widgets_urls": [
        "https://scalar.vector.im/_matrix/integrations/v1",
        "https://scalar.vector.im/api",
        "https://scalar-staging.vector.im/_matrix/integrations/v1",
        "https://scalar-staging.vector.im/api",
        "https://scalar-staging.riot.im/scalar/api"
    ],
    "bug_report_endpoint_url": "https://element.io/bugreports/submit",
    "uisi_autorageshake_app": "element-auto-uisi",
    "show_labs_settings": true,
    "room_directory": {
        "servers": ["matrix.org", "gitter.im", "libera.chat"]
    },
    "enable_presence_by_hs_url": {
        "https://matrix.org": false,
        "https://matrix-client.matrix.org": false
    },
    "terms_and_conditions_links": [
        {
            "url": "https://element.io/privacy",
            "text": "Privacy Policy"
        },
        {
            "url": "https://element.io/cookie-policy",
            "text": "Cookie Policy"
        }
    ],
    "sentry": {
        "dsn": "https://029a0eb289f942508ae0fb17935bd8c5@sentry.matrix.org/6",
        "environment": "develop"
    },
    "posthog": {
        "project_api_key": "phc_Jzsm6DTm6V2705zeU5dcNvQDlonOR68XvX2sh1sEOHO",
        "api_host": "https://posthog.element.io"
    },
    "privacy_policy_url": "https://element.io/cookie-policy",
    "features": {
        "feature_video_rooms": true,
        "feature_rust_crypto": true,
        "feature_new_room_decoration_ui": true,
        "feature_element_call_video_rooms": true
    },
    "element_call": {
        "url": "https://call.element.dev"
    },
    "map_style_url": "https://api.maptiler.com/maps/streets/style.json?key=fU3vlMsMn4Jb6dnEIFsx"
}

```

### docker-compose.yaml
```
# This compose file is compatible with Compose itself, it might need some
# adjustments to run properly with stack.

version: '3'

services:
  synapse:
    image: docker.io/matrixdotorg/synapse:latest
    # Since synapse does not retry to connect to the database, restart upon
    # failure
    restart: unless-stopped
    # See the readme for a full documentation of the environment settings
    # NOTE: You must edit homeserver.yaml to use postgres, it defaults to sqlite
    environment:
      - SYNAPSE_CONFIG_PATH=/data/homeserver.yaml
    volumes:
      # You may either store all the files in a local folder
      - ./files:/data
      # .. or you may split this between different storage points
      # - ./files:/data
      # - /path/to/ssd:/data/uploads
      # - /path/to/large_hdd:/data/media
    depends_on:
      - db
    # In order to expose Synapse, remove one of the following, you might for
    # instance expose the TLS port directly:
    ports:
      - 8008:8008/tcp
    networks:
      - matrix
  db:
    image: docker.io/postgres:12-alpine
    # Change that password, of course!
    environment:
      - POSTGRES_USER=synapse
      - POSTGRES_PASSWORD=xxx
      - POSTGRES_DB=synapse
      # ensure the database gets created correctly
      # https://element-hq.github.io/synapse/latest/postgres.html#set-up-database
      - POSTGRES_INITDB_ARGS=--encoding=UTF-8 --lc-collate=C --lc-ctype=C
    volumes:
      # You may store the database tables in a local folder..
      - ./schemas:/var/lib/postgresql/data
      # .. or store them on some high performance storage for better results
      # - /path/to/ssd/storage:/var/lib/postgresql/data
    networks:
      - matrix

  element:
    image: vectorim/element-web:latest
    ports:
      - "8088:80"
    restart: unless-stopped
    volumes:
      - ./files/element-config.json:/app/config.json
    networks:
      - matrix

# disable ipv6
networks:
   matrix:
#     driver: bridge
#     enable_ipv6: false
```
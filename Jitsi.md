Integration exists in different ways, see [third party software](https://jitsi.github.io/handbook/docs/community/third-party-software/).
- [KeyCloak adapter](https://github.com/nordeck/jitsi-keycloak-adapter) - Allow Jitsi to use Keycloak as an identity and OIDC provider. (recent commits)
- [KeyCloak integration](https://github.com/D3473R/jitsi-keycloak) - Integration of KeyCloak for authentication. (last commit 2y ago) - seems to be a separate service running on port 3000.
- [SAML to Jitsi JWT Authentification](https://github.com/Renater/Jitsi-SAML2JWT) - Intergration of SAML authentification with Shibboleth for a Jitsi Meet JWT generator. (recent commits)



# What works (Christoph, BFSE)

I did a successful integration with https://github.com/MarcelCoding/jitsi-openid
I also tried a somewhat successful integration with jitsi-keycloak-adapter, but the project doesn't meet my standards of a usable software.

Necessary config in the .env file:
```
# Enable authentication
ENABLE_AUTH=1
ENABLE_GUESTS=0
AUTH_TYPE=jwt
JWT_APP_ID=my_jitsi_app_id
JWT_APP_SECRET=my_jitsi_app_secret
JWT_ACCEPTED_ISSUERS=jitsi
JWT_ACCEPTED_AUDIENCES=jitsi
TOKEN_AUTH_URL=http://192.168.0.47:9000/room/{room}

...

JITSI_SUB=my_jitsi_app_id
JITSI_SECRET=my_jitsi_app_secret
JITSI_URL=https://192.168.0.47:8443
ISSUER_URL=http://192.168.0.47:8080/realms/Humanitarians
BASE_URL=http://192.168.0.47:9000
CLIENT_ID=jitsi
CLIENT_SECRET=xxxx
SKIP_PREJOIN_SCREEN=true
```

The rest is straightforward from the normal configuration.
Integration exists in different ways, see [third party software](https://jitsi.github.io/handbook/docs/community/third-party-software/).
- [jitsi-openid](https://github.com/MarcelCoding/jitsi-openid) - another adapter, that was used in https://github.com/digitharium/hiami-jitsi-keycloak 
- [KeyCloak adapter](https://github.com/nordeck/jitsi-keycloak-adapter) - Allow Jitsi to use Keycloak as an identity and OIDC provider. (recent commits)
- [KeyCloak integration](https://github.com/D3473R/jitsi-keycloak) - Integration of KeyCloak for authentication. (last commit 2y ago) - seems to be a separate service running on port 3000.
- [SAML to Jitsi JWT Authentification](https://github.com/Renater/Jitsi-SAML2JWT) - Intergration of SAML authentification with Shibboleth for a Jitsi Meet JWT generator. (recent commits)
- [jitsi matrix](https://github.com/matrix-org/prosody-mod-auth-matrix-user-verification) - Matrix user verification auth for Prosody for Jitsi Meet widget usage - probably that if the Matrix is KeyCloak enabled it should also cascade down.

Current implementation is done in https://github.com/digitharium/hiami-jitsi-keycloak 
